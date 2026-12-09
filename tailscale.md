# tailscale

> Ref: <https://login.tailscale.com/admin/welcome>

## Installation

### Proxy setting for tailscale

1. :warning: By default, `tailscaled` doesn't need a proxy — it bypasses TUN by itself.

   - So, run `tailscaled` without a proxy.

   - If in Clash Verge, turn on "TUN Mode" and turn off "System Proxy".

2. If login hangs, try a proxy only if direct connections to `controlplane.tailscale.com` keep timing out (This is mostly caused by upstream outbound network error or limitation).

   - If TUN handles the request, just only prepend this rule (Replace `PROXY` with your group name).

     ```yaml
     - DOMAIN,controlplane.tailscale.com,PROXY
     ```

   - If TUN is off or `tailscaled` bypasses it, add the same rule above, and also set `HTTP_PROXY` and `HTTPS_PROXY` for `tailscaled` (e.g. `http://127.0.0.1:7897`).

### Linux Installation

```bash
curl -fsSL https://tailscale.com/install.sh | sh

# Might need this: not sure.
# sudo snap remove tailscale

sudo tailscale up --ssh --accept-dns=false
tailscale status
```

### Mac Installation

```bash
brew install tailscale
sudo brew services restart tailscale
sudo tailscale up --accept-dns=false
```

### Linux installtion without sudo

```text
~/.vocal/tailscale/
├── bin/
│   ├── tailscale        # pristine official client 1.106.5
│   └── tailscaled       # pristine official daemon 1.106.5
├── tailscaled.state     # auto-created on first start (0600)
└── tailscaled.sock      # auto-created while running, removed on clean exit
```

1. Install the pristine binaries

   ```bash
   TS_HOME="$HOME/.vocal/tailscale"
   mkdir -p "$TS_HOME/bin"
   chmod 700 "$TS_HOME"

   tmp="$(mktemp -d /tmp/ts-install.XXXXXX)"
   curl -fL --retry 3 --max-time 300 -o "$tmp/ts.tgz" https://pkgs.tailscale.com/stable/tailscale_1.106.5_amd64.tgz
   tar -xzf "$tmp/ts.tgz" -C "$tmp"
   install -m 0755 "$tmp/tailscale_1.106.5_amd64/tailscale"  "$TS_HOME/bin/tailscale"
   install -m 0755 "$tmp/tailscale_1.106.5_amd64/tailscaled" "$TS_HOME/bin/tailscaled"
   rm -rf "$tmp"

   "$TS_HOME/bin/tailscale" version
   ```

1. Start the daemon

   ```bash
   TS_HOME="$HOME/.vocal/tailscale"

   # NOTE: By default, no proxy needed.
   # But if you know what you're doing, you can use it.
   # WARNING: Setting proxy may cause abnormal. Use with caution.
   # HTTP_PROXY=http://127.0.0.1:7897 \
   # HTTPS_PROXY=http://127.0.0.1:7897 \
   "$TS_HOME/bin/tailscaled" \
       --tun=userspace-networking \
       --state=$TS_HOME/tailscaled.state \
       --socket=$TS_HOME/tailscaled.sock

   # NOTE: Single line command:
   # tailscaled --socket="$HOME/.vocal/tailscale/tailscaled.sock" --state="$HOME/.vocal/tailscale/tailscaled.state" --tun=userspace-networking
   ```

1. Log in with the browser (open a second shell)

   ```bash
   TS_HOME="$HOME/.vocal/tailscale"
   "$TS_HOME/bin/tailscale" --socket="$TS_HOME/tailscaled.sock" up \
       --accept-dns=false \
       --netfilter-mode=off

   # NOTE: Single line command:
   # tailscale --socket="$HOME/.vocal/tailscale/tailscaled.sock" up --accept-dns=false
   ```

1. Verify

   ```bash
   TS_HOME="$HOME/.vocal/tailscale"
   "$TS_HOME/bin/tailscale" --socket="$TS_HOME/tailscaled.sock" status
   "$TS_HOME/bin/tailscale" --socket="$TS_HOME/tailscaled.sock" ip -4
   ```

   Optional connectivity check:

   ```bash
   "$TS_HOME/bin/tailscale" --socket="$TS_HOME/tailscaled.sock" netcheck
   ```

1. Everyday use

   ```bash
   TS="$HOME/.vocal/tailscale/bin/tailscale"
   SOCK="$HOME/.vocal/tailscale/tailscaled.sock"

   # SSH to a tailnet machine (MagicDNS works here)
   "$TS" --socket="$SOCK" ssh user@my-laptop

   # Raw TCP
   "$TS" --socket="$SOCK" nc my-laptop 5432

   # SSH through a normal sshd, using tailscaled as the transport
   ssh -o "ProxyCommand=$TS --socket=$SOCK nc %h %p" user@my-laptop

   # HTTP/HTTPS through the SOCKS5 proxy
   curl --socks5-hostname 127.0.0.1:1055 https://my-laptop.ts.net/

   # Apps that honor proxy env vars
   ALL_PROXY=socks5h://127.0.0.1:1055 ./my-app

   # Expose a local TCP service to your tailnet
   "$TS" --socket="$SOCK" serve --bg --tcp 8080 tcp://127.0.0.1:8080
   ```

1. Optional: a shell function

   ```bash
   tailscale-user() {
   "$HOME/.vocal/tailscale/bin/tailscale" \
       --socket="$HOME/.vocal/tailscale/tailscaled.sock" "$@"
   }
   ```

   Then:

   ```bash
   tailscale-user status
   tailscale-user ssh user@host
   ```

1. Stopping and restarting

   To stop, switch to the tailscale tmux window and press `Ctrl-C`.

   If you don't want it to auto-reconnect on the next start, disconnect first:

   ```bash
   TS_HOME="$HOME/.vocal/tailscale"
   "$TS_HOME/bin/tailscale" --socket="$TS_HOME/tailscaled.sock" down
   ```

   Then `Ctrl-C`.

   To restart, rerun the Step 2 command. Because `WantRunning` was preserved, it reconnects automatically; if the node key expired, it will ask you to log in again.

1. Cleanup

   Log out first so the node key is expired, then stop the daemon and remove the directory.

   ```bash
   TS_HOME="$HOME/.vocal/tailscale"
   "$TS_HOME/bin/tailscale" --socket="$TS_HOME/tailscaled.sock" logout

   # now switch to the tmux window and press Ctrl-C

   rm -rf "$TS_HOME"
   ```

## Configuration

### Set up peer relay server

1. On public server, install tailscale without sudo (follow the instruction above).

1. On public server, enable the relay.

   ```bash
   tailscale-user set --relay-server-port=36000 --relay-server-static-endpoints="<PUBLIC_SERVER_IP>:36000"
   tailscale-user ip -4
   ```

   Allow network firewall for inbound UDP traffic on port 36000 for `0.0.0.0/0`.

1. In the tailscale admin console website, open Access Controls. Add this to `grants` to allow all members.

   For `dst` below, we need to fill the public server's tailscale virtual ip address.

   ```json
   {
     "src": ["autogroup:member"],
     "dst": ["<PUBLIC_SERVER_TAILSCALE_VIRTUAL_IP>"],
     "app": {"tailscale.com/cap/relay": []},
   },
   ```

1. From one client, ping the other client. Look for `via peer-relay` when direct connections fail.

   ```bash
   tailscale debug peer-relay-servers
   tailscale ping "<peer-tailscale-ip>"
   ```

1. Check active sessions on the relay.

   ```bash
   tailscale-user debug peer-relay-sessions
   ```
