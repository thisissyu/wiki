# tailscale

> Ref: https://login.tailscale.com/admin/welcome

## Installation

### Linux Installation

```bash
curl -fsSL https://tailscale.com/install.sh | sh

# Might need this: not sure.
# sudo snap remove tailscale

# Set proxy:
sudo mkdir -p /etc/systemd/system/tailscaled.service.d/
sudo tee /etc/systemd/system/tailscaled.service.d/override.conf > /dev/null <<EOF
[Service]
Environment="HTTP_PROXY=http://127.0.0.1:7897"
Environment="HTTPS_PROXY=http://127.0.0.1:7897"
Environment="ALL_PROXY=socks5://127.0.0.1:7897"
EOF
sudo systemctl daemon-reload
sudo systemctl restart tailscaled
sudo systemctl show tailscaled --property=Environment
# The output should be like: `Environment=HTTP_PROXY=http://127.0.0.1:7897 HTTPS_PROXY=http://127.0.0.1:7897 ALL_PROXY=socks5://127.0.0.1:7897`

# Start tailscale
sudo tailscale up --ssh --accept-dns=false
tailscale status
```

### Mac Installation

```bash
brew install tailscale
sudo mkdir -p /etc/tailscale
sudo vim /etc/tailscale/tailscaled-env.txt
```

```text
HTTP_PROXY=http://127.0.0.1:7897
HTTPS_PROXY=http://127.0.0.1:7897
```

```bash
sudo brew services restart tailscale
sudo tailscale up --accept-dns=false
```
