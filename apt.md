# apt

## Use apt with proxy

```bash
sudo apt-get -o Acquire::https::Proxy=http://127.0.0.1:7897 \
    -o APT::Update::Error-Mode=any update &&
sudo apt-get -o Acquire::https::Proxy=http://127.0.0.1:7897 \
    install tailscale tailscale-archive-keyring
```
