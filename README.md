# openpilot-setup

## SSH

1. Add SSH key to github

2. Add github to comma device in networking

3. SSH into comma
```
ssh comma@<ip_addr>
```

## Setup ngrok

1. Remount / as rw
```
sudo mount -o remount,rw /
```

2. Install ngrok
```
curl -s https://ngrok-agent.s3.amazonaws.com/ngrok.asc | sudo tee /etc/apt/trusted.gpg.d/ngrok.asc >/dev/null && echo "deb https://ngrok-agent.s3.amazonaws.com buster main" | sudo tee /etc/apt/sources.list.d/ngrok.list && sudo apt update && sudo apt install ngrok
```

3. Remount /persist as rw:
```
sudo mount -o remount,rw /persist
```

4. Create ngrok directory in /persist:
```
sudo mkdir -p /persist/ngrok
```

5. Remount / as rw
```
sudo mount -o remount,rw /
```

6. Create ngrok config file:
```
sudo nano /persist/ngrok/ngrok.yml
```

7. Add your [auth_token](https://dashboard.ngrok.com/get-started/your-authtoken) and [domain](https://dashboard.ngrok.com/domains) from ngrok website and copy the modified example into ngrok.yml

```
version: "3"
agent:
    authtoken: <auth_token>
endpoints:
  - name: comma
    url: <domain>
    upstream:
      url: 8082
```

8. Remount / as rw, Install ngrok as service, Start ngrok as service, Reboot and test
```
sudo mount -o remount,rw /
sudo ngrok service install --config /persist/ngrok/ngrok.yml
sudo ngrok service start
sudo reboot
```

## Install traccar

1. Mount and clone traccar-python-client
```
sudo mount -o remount,rw /persist
cd /persist
git clone https://github.com/webnizam/traccar-python-client
cd traccar-python-client
```

2. Edit .env config
```
sudo nano .env
```

```
DB_PATH=/run/shm/gps_data.db
BUFFER_SIZE=10
SERVER_URL=<traccar server URL>
DEVICE_ID=<traccar device ID>
UPDATE_FREQUENCY=5
```

3. Remount / as rw, run setup sevice, reboot and test
```
sudo mount -o remount,rw /
sudo bash setup_service.sh
sudo reboot
systemctl status gps-tracker.service
```

## Enable/Disable traccar
```
sudo mount -o remount,rw /

# Disable
sudo systemctl stop gps-tracker.service
sudo systemctl disable gps-tracker.service

# Enable
sudo systemctl start gps-tracker.service
sudo systemctl enable gps-tracker.service

sudo reboot
systemctl status gps-tracker.service
```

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

2. Create the CGNAT gateway helper script `/data/tailscale/allow_cgnat_gw.sh` (see the CGNAT section below for why this is needed):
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

4. Run the installer and authenticate Tailscale (`--ssh` enables Tailscale SSH):
```bash
sudo /data/tailscale/reinstall_tailscale.sh
sudo tailscale up --ssh
```

5. Add the auto-reinstall hook to `/data/continue.sh` before `cd /data/openpilot` so `/etc` changes are restored automatically after an AGNOS OS update. Note the use of `sudo -n test -x` because `/data/tailscale` is `0700` owned by `root`:
```bash
if [ ! -f /etc/systemd/system/tailscaled.service ] || [ ! -x /etc/NetworkManager/dispatcher.d/90-tailscale-cgnat-gw ]; then
  if sudo -n test -x /data/tailscale/reinstall_tailscale.sh; then
    (sudo -n mount -o remount,rw / 2>/dev/null || true; sudo -n /data/tailscale/reinstall_tailscale.sh) >/tmp/tailscale-reinstall.log 2>&1 &
  fi
fi
```

## Fix Tailscale on CGNAT Wi-Fi Networks (100.64.0.0/10)

Tailscale creates an `iptables` rule in `ts-input` (`-A ts-input -s 100.64.0.0/10 ! -i tailscale0 -j DROP`) to prevent CGNAT IP spoofing. If a Wi-Fi network assigns an address in `100.64.0.0/10` (common on apartment/managed ISPs), Tailscale drops inbound traffic and ICMP packets from the Wi-Fi gateway (e.g. `100.64.0.1`).

The `/data/tailscale/allow_cgnat_gw.sh` script and `/etc/NetworkManager/dispatcher.d/90-tailscale-cgnat-gw` hook (both installed automatically by `reinstall_tailscale.sh` above) insert `INPUT` exceptions above `ts-input` for the active `wlan0` gateway IP and ICMP on `100.64.0.0/10` whenever `wlan0` uses CGNAT, and remove them when `wlan0` disconnects or switches to a standard LAN subnet.

Verify active rules with:
```bash
sudo iptables -vnL INPUT | head -n 10
```

## Fix WPA2/WPA3 Transition Mode Wi-Fi ("Wrong password" Error)

Some Wi-Fi networks running **WPA2/WPA3 Transition Mode** (`WPA2-PSK+SAE-CCMP`) cause openpilot/StarPilot's NetworkManager connection to fail the 4-way handshake (`CTRL-EVENT-DISCONNECTED` / authentication timeout), which the UI mislabels as `"Wrong password"`. In addition, concurrent 2.4 GHz hotspots on a different channel force MCC channel time-slicing.

1. Find the saved NetworkManager profile name (`openpilot connection <WIFI_SSID>`):
```bash
nmcli con show
```

2. Configure PMF optional (`pmf 2`), disable Wi-Fi powersave (`powersave 2`), clear strict cipher pins, and lock to `bg` if connecting on 2.4 GHz:
```bash
CONN="openpilot connection <WIFI_SSID>"
sudo nmcli con mod "$CONN" \
  802-11-wireless-security.key-mgmt wpa-psk \
  802-11-wireless-security.pmf 2 \
  802-11-wireless-security.proto "" \
  802-11-wireless-security.pairwise "" \
  802-11-wireless-security.group "" \
  802-11-wireless.powersave 2 \
  802-11-wireless.band bg
```

3. Optional: if openpilot overwrites the profile properties or if you only want Wi-Fi connected without taking over the default route from LTE (`ipv4.never-default yes` disables routing internet traffic over Wi-Fi; omit `ipv4.never-default yes` for normal Wi-Fi routing), add a background guard in `/data/continue.sh`:
```bash
(
  CONN="openpilot connection <WIFI_SSID>"
  if nmcli -g connection.id con show "$CONN" >/dev/null 2>&1; then
    PMF=$(nmcli -g 802-11-wireless-security.pmf con show "$CONN" 2>/dev/null)
    if [ "$PMF" != "2" ] && [ "$PMF" != "2 (optional)" ]; then
      sudo -n nmcli con mod "$CONN" 802-11-wireless-security.pmf 2 802-11-wireless.powersave 2 802-11-wireless.band bg 2>/dev/null || true
    fi
  fi
) >/dev/null 2>&1 &
```

4. If a weak edge-of-range AP (`< -80 dBm`) passes ICMP pings but stalls TCP/HTTPS uploads, large frames may be dropping over the RF link (test with `ping -c 4 -M do -s 1200 <gateway>` vs `-s 500 <gateway>`). You can test a smaller MTU (`802-11-wireless.mtu`), set `ipv4.never-default yes` while keeping LTE as default route, or move closer to / add a repeater for that AP.


