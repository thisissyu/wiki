# mihomo-clash-verge-rev

> Ref: <https://github.com/clash-verge-rev/clash-verge-rev>

## Enable TUN service

:warning: After TUN mode is enabled, the "System Proxy" mode should be switch off.

<p><img src=".assets/mihomo-clash-verge-rev/img/2026-12-13-16-49-27.png" alt="" width=75% style="display: block; margin: auto;"></p>

### Enable TUN service for Linux

```bash
sudo clash-verge-service-install
sudo systemctl daemon-reload
sudo systemctl enable --now clash-verge-service
sudo systemctl status clash-verge-service
```

## Kill Switch with nftables (Debian + Clash Verge Rev)

Objective:

- All regular outbound internet traffic must pass through Clash, which determines whether to use `PROXY` or `DIRECT` based on its routing rules.
- If Clash is not running, crashes, or its TUN interface becomes unavailable, applications must not be allowed to bypass Clash and connect directly to the internet.
- Replies to established inbound connections (e.g., SSH and RDP) are allowed to bypass Clash.

1. Environment

   - Debian Linux (systemd 262)
   - Clash Verge Rev
   - TUN interface: `Meta`
   - Physical network interfaces: `wlp3s0`, `enp2s0`
   - Network manager: NetworkManager

   The following configuration is specific to this environment. Commands automatically create or overwrite the corresponding configuration files. Perform these steps on a machine where local network recovery is possible.

1. Create nftables Rules

   ```bash
   sudo mkdir -p /etc/nftables.d

   sudo tee /etc/nftables.d/clash-guard.nft >/dev/null <<'EOF'
   table inet clash_guard {
       set mihomo_svc {
           type cgroupsv2
       }

       chain output_guard {
           type filter hook output priority filter; policy drop;

           oifname "lo" accept
           oifname "Meta" accept

           oifname { "wlp3s0", "enp2s0" } ct direction reply ct state established counter accept

           oifname { "wlp3s0", "enp2s0" } udp sport 68 udp dport 67 accept
           oifname { "wlp3s0", "enp2s0" } udp sport 546 udp dport 547 accept

           oifname { "wlp3s0", "enp2s0" } icmpv6 type {
               nd-router-solicit,
               nd-neighbor-solicit,
               nd-neighbor-advert
           } accept

           meta l4proto { tcp, udp } socket cgroupv2 level 2 @mihomo_svc accept

           counter drop
       }

       chain forward_guard {
           type filter hook forward priority filter; policy drop;

           oifname "Meta" accept
           iifname "Meta" ct state established,related accept

           counter drop
       }
   }
   EOF
   ```

   Validate the configuration syntax:

   ```bash
   sudo nft -c -f /etc/nftables.d/clash-guard.nft
   ```

1. Configure the Mihomo Service Allowlist

   Configure systemd to automatically maintain the Mihomo service's cgroup allowlist, allowing Clash to establish outbound connections according to its routing rules.

   ```bash
   sudo mkdir -p /etc/systemd/system/clash-verge-service.service.d

   sudo tee /etc/systemd/system/clash-verge-service.service.d/90-clash-guard.conf >/dev/null <<'EOF'
   [Service]
   NFTSet=cgroup:inet:clash_guard:mihomo_svc
   EOF
   ```

1. Create the Kill Switch Service

   ```bash
   sudo tee /etc/systemd/system/clash-guard.service >/dev/null <<'EOF'
   [Unit]
   Description=Clash Fail-Closed Firewall
   DefaultDependencies=no
   Wants=network-pre.target
   Before=network-pre.target clash-verge-service.service shutdown.target
   After=local-fs.target nftables.service
   Conflicts=shutdown.target

   [Service]
   Type=oneshot
   RemainAfterExit=yes
   ExecStart=/usr/sbin/nft -f /etc/nftables.d/clash-guard.nft

   [Install]
   WantedBy=sysinit.target
   EOF
   ```

1. Configure the NetworkManager Startup Dependency

   Ensure NetworkManager starts only after the Kill Switch has been successfully loaded.

   ```bash
   sudo mkdir -p /etc/systemd/system/NetworkManager.service.d

   sudo tee /etc/systemd/system/NetworkManager.service.d/90-require-clash-guard.conf >/dev/null <<'EOF'
   [Unit]
   Requires=clash-guard.service
   After=clash-guard.service
   EOF
   ```

1. Enable the Kill Switch

   ```bash
   sudo systemctl daemon-reload
   sudo systemctl enable clash-guard.service
   ```

1. Reboot the System

   ```bash
   sudo reboot
   ```

   The Kill Switch will be loaded automatically during system startup.

1. Expected Behavior

   | Scenario                    | Behavior                                                           |
   | --------------------------- | ------------------------------------------------------------------ |
   | Clash is running normally   | Traffic is routed according to Clash rules                         |
   | Clash selects DIRECT        | Clash is allowed to establish a direct connection                  |
   | Clash is not running        | Regular outbound internet traffic is blocked                       |
   | Clash crashes or exits      | Applications are prevented from falling back to direct connections |
   | TUN becomes unavailable     | Applications are prevented from bypassing TUN                      |
   | Inbound SSH/RDP connections | Established connection replies are allowed directly                |
   | System reboots              | Kill Switch loads automatically                                    |

   Core principle: Clash controls traffic routing, while nftables prevents regular outbound traffic from bypassing Clash.

   Note: This configuration protects conventional IP outbound and forwarded traffic. It does not guarantee absolute leak prevention for every protocol, isolated network namespace, or privileged operation.

### Allow Tailscale (optional, for tailscale + kill switch)

`tailscaled` bypasses TUN on purpose, so the kill switch drops all of its traffic and `tailscale up` never finishes. Allow it by cgroup.

1. In `/etc/nftables.d/clash-guard.nft`, add a second cgroup set next to `mihomo_svc`:

   ```nft
   set tailscaled_svc {
       type cgroupsv2
   }
   ```

   and add these lines inside `output_guard`, just before `counter drop`:

   ```nft
   meta l4proto { tcp, udp } socket cgroupv2 level 2 @tailscaled_svc accept
   oifname "tailscale0" accept
   oifname { "wlp3s0", "enp2s0" } udp sport 41641 accept
   ```

2. Let systemd maintain the set, the same way as the mihomo allowlist:

   ```bash
   sudo mkdir -p /etc/systemd/system/tailscaled.service.d
   sudo tee /etc/systemd/system/tailscaled.service.d/90-clash-guard.conf >/dev/null <<'EOF'
   [Service]
   NFTSet=cgroup:inet:clash_guard:tailscaled_svc
   EOF
   sudo systemctl daemon-reload
   ```

3. Check the file, replace the running table, then restart both services:

   ```bash
   sudo nft -c -f /etc/nftables.d/clash-guard.nft
   { echo "delete table inet clash_guard"; cat /etc/nftables.d/clash-guard.nft; } | sudo nft -f -
   sudo systemctl restart clash-verge-service tailscaled
   ```

4. Verify:

   ```bash
   sudo nft list set inet clash_guard tailscaled_svc
   # elements = { "system.slice/tailscaled.service" }

   tailscale status
   # 100.x.x.x   <hostname>   <you>@   linux   -
   ```

> :warning: Reloading the table empties both cgroup sets; systemd refills them only at service start. Restart both services after every reload, or you lock yourself out.

> `tailscale netcheck` probes from the CLI process, not `tailscaled.service`, so it reports `UDP: false`. Run it in the service cgroup:
>
> ```bash
> sudo bash -c 'echo $$ > /sys/fs/cgroup/system.slice/tailscaled.service/cgroup.procs; exec tailscale netcheck'
> ```

## Make DNS work with LAN exclusion (optional, for tailscale)

In some cases (for example, tailscale on windows), we need to add all private ip ranges into `tun.route-exclude-address` to prevent loopback problem.

But in this situation:

- if we switch to linux with the same clash profile, and with using kill switch, the apt will fails because the system LAN resolver lives in this field → never enters the TUN → the nft kill switch drops it.
- if we want to visit some website aboard, the system resolver will also fail because it is not allowed to go out of the LAN.

So in this case, we need to set a global DNS resolver that is independent of the LAN.

These addresses are only a placeholder destination. clash runtime config `dns-hijack: any:53` intercepts the packet inside the TUN and mihomo answers it with its own nameserver. The public resolver is never actually contacted.

```bash
sudo vim /etc/NetworkManager/conf.d/99-dns-none.conf
```

```text
[main]
dns=none
```

```bash
sudo vim /etc/resolv.conf
```

Comment the existing nameserver lines and add the following:

```text
nameserver 114.114.114.114
nameserver 223.5.5.5
```

```bash
sudo systemctl reload NetworkManager
```

## Specify take care of ssh network traffic

For example: SSH → local Clash → 192.168.31.224 on port 22

```bash
sudo apt install netcat-openbsd
vim ~/.ssh/config
```

```text
Host 192.168.31.224
    ProxyCommand /usr/bin/nc.openbsd -X 5 -x 127.0.0.1:7897 %h %p
```

```bash
ssh user@192.168.31.224
```

## DNS Configuration

<p><img src=".assets/mihomo-clash-verge-rev/img/2026-11-01-01-54-32.png" alt="" width=100% style="display: block; margin: auto;"></p>

## Fix WSL2 IPv6 SSH Timeout

After switching Clash Verge Rev nodes or TUN, WSL2 may fail to connect to IPv6 SSH addresses.

Run this command in WSL2:

```bash
sudo ip -6 neigh del fdfe:dcba:9876::2 dev eth2 2>/dev/null || true; ping -6 -I eth2 -c 1 -W 2 fdfe:dcba:9876::2
```

This clears the old network cache and reconnects to the TUN gateway. It does not restart WSL2 or Clash. After running it, try SSH again.
