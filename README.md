# openpilot-setup

## Install Tailscale (Persists Across Reboots & AGNOS Updates)

AGNOS rootfs updates wipe `/etc/systemd/system/` and `/etc/NetworkManager/dispatcher.d/`, while `/data/` persists across updates. Storing the static `tailscale` and `tailscaled` arm64 binaries under `/data/tailscale/` and restoring the service from `/data/continue.sh` keeps Tailscale working automatically after every reboot and OS update.

1. Download the latest static arm64 Tailscale tarball from `https://pkgs.tailscale.com/stable/` and install into `/data/tailscale/`:
```bash
sudo mkdir -p /data/tailscale
cd /tmp
curl -fsSL https://pkgs.tailscale.com/stable/tailscale_latest_arm64.tgz -o tailscale.tgz
tar -xzf tailscale.tgz
sudo cp tailscale_*_arm64/tailscale tailscale_*_arm64/tailscaled /data/tailscale/
sudo chmod 755 /data/tailscale/tailscale /data/tailscale/tailscaled
sudo chmod 700 /data/tailscale
rm -rf /tmp/tailscale.tgz /tmp/tailscale_*_arm64
```

2. Create `/data/tailscale/allow_cgnat_gw.sh` so Tailscale works on CGNAT (`100.64.0.0/10`) Wi-Fi networks: Tailscale's `ts-input` firewall drops inbound traffic from `100.64.0.0/10` outside `tailscale0`, which blocks packets from CGNAT Wi-Fi gateways (e.g. `100.64.0.1`). This helper inserts `INPUT` exceptions above `ts-input` when `wlan0` uses CGNAT and cleans them up otherwise:
```bash
sudo tee /data/tailscale/allow_cgnat_gw.sh >/dev/null << 'EOF'
#!/bin/bash
set -u

ACTION="${1:-up}"

# Remove any existing CGNAT gateway rules managed by this script
while iptables -S INPUT 2>/dev/null | grep -q "ts-wlan0-cgnat-gw"; do
  RULE=$(iptables -S INPUT | grep "ts-wlan0-cgnat-gw" | head -n 1 | sed "s/^-A /-D /")
  [ -n "$RULE" ] && iptables $RULE || break
done

if [ "$ACTION" = "down" ]; then
  exit 0
fi

WLAN_IP=$(ip -4 -o addr show wlan0 2>/dev/null | awk '{print $4}' | cut -d/ -f1 | head -n 1)
if ! [[ "${WLAN_IP:-}" =~ ^100\.(6[4-9]|[7-9][0-9]|1[01][0-9]|12[0-7])\. ]]; then
  exit 0
fi

GW=$(ip route show dev wlan0 default 2>/dev/null | awk '/default via /{print $3; exit}')
if [ -z "$GW" ]; then
  GW=$(nmcli -g DHCP4.OPTION dev show wlan0 2>/dev/null | grep -oE '(^| \| )routers = [0-9.]+' | awk -F'= ' '{print $2}' | head -n 1)
fi

iptables -I INPUT 1 -i wlan0 -p icmp -s 100.64.0.0/10 -m comment --comment ts-wlan0-cgnat-gw -j ACCEPT
if [[ "${GW:-}" =~ ^100\.(6[4-9]|[7-9][0-9]|1[01][0-9]|12[0-7])\. ]]; then
  iptables -I INPUT 1 -i wlan0 -s "$GW/32" -m comment --comment ts-wlan0-cgnat-gw -j ACCEPT
fi
EOF
sudo chmod 755 /data/tailscale/allow_cgnat_gw.sh
```

3. Create `/data/tailscale/reinstall_tailscale.sh` to install the systemd unit, NetworkManager dispatcher hook, and CLI symlink:
```bash
sudo tee /data/tailscale/reinstall_tailscale.sh >/dev/null << 'EOF'
#!/bin/bash
set -e

mount -o remount,rw / 2>/dev/null || true

# Create the systemd service file
cat << 'SRV' > /etc/systemd/system/tailscaled.service
[Unit]
Description=Tailscale node agent
After=network-pre.target
Wants=network-pre.target

[Service]
ExecStart=/data/tailscale/tailscaled --state=/data/tailscale/tailscaled.state --socket=/run/tailscale/tailscaled.sock
ExecStartPost=/bin/bash -c 'for i in 1 2 3 4 5; do iptables -L ts-input >/dev/null 2>&1 && break; sleep 1; done; /data/tailscale/allow_cgnat_gw.sh up || true'
Restart=on-failure
RestartSec=5

[Install]
WantedBy=multi-user.target
SRV

# Install NetworkManager dispatcher hook for CGNAT (100.64.0.0/10) Wi-Fi networks
mkdir -p /etc/NetworkManager/dispatcher.d
cat << 'DISP' > /etc/NetworkManager/dispatcher.d/90-tailscale-cgnat-gw
#!/bin/bash
if [ "${1:-}" = "wlan0" ]; then
  case "${2:-}" in
    up|dhcp4-change|down)
      /data/tailscale/allow_cgnat_gw.sh "$2" || true
      ;;
  esac
fi
DISP
chmod 755 /etc/NetworkManager/dispatcher.d/90-tailscale-cgnat-gw

# Enable and start the service
systemctl daemon-reload
systemctl enable --now tailscaled.service

# Link the CLI tool (run via 'sudo tailscale ...' since /data/tailscale is 0700 root)
ln -sf /data/tailscale/tailscale /usr/local/bin/tailscale

# Apply CGNAT gateway rule immediately if wlan0 is already up
/data/tailscale/allow_cgnat_gw.sh up || true

echo "Tailscale service reinstalled and running!"
EOF
sudo chmod 755 /data/tailscale/reinstall_tailscale.sh
```

4. Run the installer, authenticate Tailscale (`--ssh` enables Tailscale SSH), and optionally verify CGNAT rules:
```bash
sudo /data/tailscale/reinstall_tailscale.sh
sudo tailscale up --ssh
sudo iptables -vnL INPUT | head -n 10
```

5. Add the auto-reinstall hook to `/data/continue.sh` before `cd /data/openpilot` so `/etc` changes are restored automatically after an AGNOS OS update. Note the use of `sudo -n test -x` because `/data/tailscale` is `0700` owned by `root`:
```bash
if [ ! -f /etc/systemd/system/tailscaled.service ] || [ ! -x /etc/NetworkManager/dispatcher.d/90-tailscale-cgnat-gw ]; then
  if sudo -n test -x /data/tailscale/reinstall_tailscale.sh; then
    (sudo -n mount -o remount,rw / 2>/dev/null || true; sudo -n /data/tailscale/reinstall_tailscale.sh) >/tmp/tailscale-reinstall.log 2>&1 &
  fi
fi
```

## Upgrade qcamera.ts Resolution & Wide-Angle View

By default, openpilot/StarPilot encodes `qcamera.ts` from the narrow road camera at `526x330 @ 256 kbps` (~138 MB/hr). Because the Qualcomm hardware video encoder (`msm_vidc_venc`) performs hardware downscaling in real time while driving, bumping `qcam_encoder_info` in `/data/openpilot/openpilot/system/loggerd/loggerd.h` to **wide-angle `1052x660 @ 750 kbps`** (~5.6 MB/min, ~340 MB/hr) upgrades the uploaded `qcamera.ts` feed with negligible extra CPU or parked battery drain.

1. Save `/data/patch_qcamera.sh` so you can re-apply the patch and rebuild `encoderd`/`loggerd` in one command after openpilot/StarPilot updates:
```bash
cat << 'EOF' > /data/patch_qcamera.sh
#!/usr/bin/env bash
set -euo pipefail

HEADER="/data/openpilot/openpilot/system/loggerd/loggerd.h"

python3 - "$HEADER" << 'PY'
import sys
from pathlib import Path

p = Path(sys.argv[1])
text = p.read_text()

replacements = [
    (
        "  static EncoderSettings QcamEncoderSettings() {\n"
        "    return EncoderSettings{.encode_type = cereal::EncodeIndex::Type::QCAMERA_H264, .bitrate = 256'000, .gop_size = 15};\n"
        "  }",
        "  static EncoderSettings QcamEncoderSettings() {\n"
        "    return EncoderSettings{.encode_type = cereal::EncodeIndex::Type::QCAMERA_H264, .bitrate = 750'000, .gop_size = 15};\n"
        "  }",
        "QcamEncoderSettings",
    ),
    (
        "  .frame_width = 526,\n"
        "  .frame_height = 330,",
        "  .frame_width = 1052,\n"
        "  .frame_height = 660,",
        "qcam_encoder_info dimensions",
    ),
    (
        "const LogCameraInfo narrow_road_camera_info{\n"
        "  .thread_name = \"narrow_road_cam_encoder\",\n"
        "  .stream_type = VISION_STREAM_NARROW_ROAD,\n"
        "  .encoder_infos = {main_road_encoder_info, qcam_encoder_info}\n"
        "};\n\n"
        "const LogCameraInfo wide_road_camera_info{\n"
        "  .thread_name = \"wide_road_cam_encoder\",\n"
        "  .stream_type = VISION_STREAM_WIDE_ROAD,\n"
        "  .encoder_infos = {main_wide_road_encoder_info}\n"
        "};",
        "const LogCameraInfo narrow_road_camera_info{\n"
        "  .thread_name = \"narrow_road_cam_encoder\",\n"
        "  .stream_type = VISION_STREAM_NARROW_ROAD,\n"
        "  .encoder_infos = {main_road_encoder_info}\n"
        "};\n\n"
        "const LogCameraInfo wide_road_camera_info{\n"
        "  .thread_name = \"wide_road_cam_encoder\",\n"
        "  .stream_type = VISION_STREAM_WIDE_ROAD,\n"
        "  .encoder_infos = {main_wide_road_encoder_info, qcam_encoder_info}\n"
        "};",
        "narrow/wide qcam attachment",
    ),
]

for old, new, label in replacements:
    if new in text:
        print(f"Already patched: {label}")
    elif old in text:
        text = text.replace(old, new, 1)
        print(f"Patched: {label}")
    else:
        raise SystemExit(f"ERROR: Could not find expected block for {label}")

p.write_text(text)
PY

export PATH="/usr/local/venv/bin:$PATH"
cd /data/openpilot
scons -j4 openpilot/system/loggerd/encoderd openpilot/system/loggerd/loggerd
EOF
chmod 755 /data/patch_qcamera.sh
```

2. Apply and build (keep `/data/openpilot/prebuilt` intact so boot does not trigger a full rebuild):
```bash
/data/patch_qcamera.sh
```

3. To revert before updating StarPilot/openpilot:
```bash
cd /data/openpilot
git checkout -- openpilot/system/loggerd/loggerd.h
PATH="/usr/local/venv/bin:$PATH" scons -j4 openpilot/system/loggerd/encoderd openpilot/system/loggerd/loggerd
```
