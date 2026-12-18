# sing-box

## Simple way

1. Reinstall VPS by dd script

   1. Download dd script

      - For overseas VPS:

        ```bash
        curl -O https://raw.githubusercontent.com/bin456789/reinstall/main/reinstall.sh || wget -O ${_##*/} $_
        ```

      - For mainland VPS

        ```bash
        curl -O https://cnb.cool/bin456789/reinstall/-/git/raw/main/reinstall.sh || wget -O ${_##*/} $_
        ```

   1. Prepare dd. You must record the auto generated password, otherwide you can't login VPS after dd.

      ```bash
      bash reinstall.sh debian 13 --no-cloud-kernel
      ```

   1. Reboot to apply dd.

      ```bash
      reboot
      ```

      If IPv4 keeps disappearing and `dhcpcd` logs `10 second defence failed`, use the VPS console to disable ARP conflict checks for that interface. Replace `ens18` with the name from `ip -br link`.

      ```bash
      printf '\ninterface ens18\nnoarp\n' >> /etc/dhcpcd.conf
      systemctl restart networking
      ip -4 addr
      ```

1. In VPS, run command below and get hy2 link in console output

   ```bash
   bash <(wget -qO- -o- https://github.com/233boy/sing-box/raw/main/install.sh)
   sb log none
   sb del hy
   sb add reality 443
   sb sni reality www.bing.com
   ```

1. In local computer, deploy this below with docker compose, then visit `http://127.0.0.1:8087/url-encoder`, convert vless link to encoded version.

   > Ref: <https://github.com/corentinth/it-tools>

   ```yaml
   services:
     it-tools:
       image: corentinth/it-tools:latest
       container_name: it-tools
       restart: unless-stopped
       ports:
         - "8087:80"
   ```

1. In local computer, deploy this below with docker compose, then visit `http://127.0.0.1:25500/sub?target=clash&url=<Paste your encoded vless link here>`

   > Ref: <https://github.com/asdlokj1qpi233/subconverter>

   ```yaml
   version: "3"
   services:
     subconverter:
       image: asdlokj1qpi23/subconverter:latest
       container_name: subconverter
       ports:
         - "25500:25500"
       restart: always
   ```

1. Manually change port (usually for TCP and UDP both in 443)

   ```bash
   vi /etc/sing-box/conf/VLESS-REALITY-1915.json
   # Change "listen_port": 1915 to "listen_port": 443.
   ```

   ```bash
   # Check and restart
   sb bin check -c /etc/sing-box/config.json -C /etc/sing-box/conf
   sb restart
   ```

1. Speed test and optimize

   ```bash
   # Optimize TCP:
   bash <(curl -fsSL https://raw.githubusercontent.com/Kylin010/tcpfit/main/tcpfit.sh)
   # Speed test:
   bash <(curl -sL https://run.NodeQuality.com)
   bash <(curl -fsSL https://raw.githubusercontent.com/ibsgss/TcpQuality/main/runTcpQuality.sh)
   ```

## Deploy s-ui in VPS

> Ref: <https://github.com/alireza0/s-ui>

1. Set allow policy in vps frontend firewall

   Create an allow policy group, then check and ensure this group contains two policies below, and not open port 2095.

   The keypoint is, we should allow port 22 and port 443, while keep port 2095 closed.

   | Key           | Value     |
   | ------------- | --------- |
   | Direction     | Inbound   |
   | Protocol      | TCP       |
   | Port Range    | 22        |
   | Authorized IP | 0.0.0.0/0 |
   | Note          | SSH       |

   | Key           | Value     |
   | ------------- | --------- |
   | Direction     | Inbound   |
   | Protocol      | TCP       |
   | Port Range    | 443       |
   | Authorized IP | 0.0.0.0/0 |
   | Note          | Reality   |

1. Install s-ui

   ```bash
   bash <(curl -Ls https://raw.githubusercontent.com/alireza0/s-ui/master/install.sh)
   # NOTE: Input `n` to keep default settings.

   s-ui
   # NOTE: Select `6` to set username and password.
   ```

1. In your current physical laptop, run:

   ```bash
   ssh <VPS_PORT> root@<VPS_IP> -N -L 127.0.0.1:2095:127.0.0.1:2095 -L 127.0.0.1:2096:127.0.0.1:2096
   # NOTE: In your laptop browser, open: http://127.0.0.1:2095/app/
   ```

1. Panel settings:

   - TLS Settings → Add

     | Setting              | Value                     |
     | -------------------- | ------------------------- |
     | Name                 | `Reality`                 |
     | Type                 | `Reality`                 |
     | SNI                  | `www.microsoft.com`       |
     | Handshake Server     | `www.microsoft.com`       |
     | Server Port          | `443`                     |
     | Private / Public Key | Click Generate            |
     | Short IDs            | Click Refresh to generate |
     | Fingerprint          | `Chrome`                  |
     | ECH                  | Disabled                  |

     Click Save.

   - Inbounds → Add

     Server Side

     | Setting          | Value        |
     | ---------------- | ------------ |
     | Type             | `VLESS`      |
     | Tag              | `US-Reality` |
     | Address          | `::`         |
     | Port             | `443`        |
     | Enable Transport | Disabled     |
     | Clients          | `None`       |
     | TLS Template     | `Reality`    |
     | Enable Multiplex | Disabled     |

     Client Side

     | Setting             | Value            |
     | ------------------- | ---------------- |
     | Network             | `TCP/UDP`        |
     | UDP Packet Encoding | `none`           |
     | Dial Options        | Leave as default |
     | Multi Domain        | Click `+`        |
     | Address             | `<VPS_IP>`       |
     | Port                | `443`            |

     Click Save.

   - Clients → Add

     Basics

     | Setting        | Value               |
     | -------------- | ------------------- |
     | Enable         | Enabled             |
     | Name           | `myuser`            |
     | Inbounds       | Select `US-Reality` |
     | Other Settings | Leave as default    |

     Config

     | Setting        | Value                   |
     | -------------- | ----------------------- |
     | VLESS UUID     | Automatically generated |
     | VLESS Flow     | `xtls-rprx-vision`      |
     | Other Settings | Leave as default        |

     Click Save.

1. Get Subscription Link

   Go to Clients → Find myuser → Copy Subscription Link.

   | Setting           | Value                           |
   | ----------------- | ------------------------------- |
   | Subscription Port | `2096` (default)                |
   | Subscription Path | `/sub/` (default)               |
   | Subscription URL  | `http://127.0.0.1:2096/sub/...` |
   | Node Address      | VPS Public IP                   |
   | Node Port         | `443`                           |

   Import the subscription URL into your proxy client and update the subscription.

## Manually Setting Up sing-box on a VPS: VLESS + REALITY + AT&T IPv6

Environment: Debian VPS, sing-box 1.14.3, XpertV6, and Clash Verge Rev on Windows.

Goal: Connect to a VPS using VLESS + REALITY and route outbound traffic through a specific AT&T IPv6 address.

1. Prepare the IPv6 Address

   Make sure XpertV6 has assigned the leased IPv6 address to your VPS.

   Verify:

   ```bash
   curl -6 --interface YOUR_ATT_IPV6 https://api6.ipify.org
   ```

   Expected output: `YOUR_ATT_IPV6`.

2. Install sing-box

   Use the [official installation script](https://sing-box.sagernet.org/installation/):

   ```bash
   curl -fsSL https://sing-box.app/install.sh | sh
   sing-box version
   ```

   Make sure TCP port 443 is available:

   ```bash
   ss -lntp '( sport = :443 )'
   ```

3. Generate REALITY Credentials

   ```bash
   sing-box generate uuid
   sing-box generate reality-keypair
   sing-box generate rand --hex 8
   ```

   Save the generated values:

   - `UUID`
   - `PrivateKey`
   - `PublicKey`
   - `Short ID`

   Keep the private key on your VPS. Never share it.

4. Configure the Server

   Edit `/etc/sing-box/config.json`:

   ```json
   {
     "log": {
       "level": "info"
     },
     "dns": {
       "servers": [{ "type": "local", "tag": "local" }],
       "strategy": "ipv6_only"
     },
     "inbounds": [
       {
         "type": "vless",
         "listen": "0.0.0.0",
         "listen_port": 443,
         "users": [
           {
             "uuid": "YOUR_UUID",
             "flow": "xtls-rprx-vision"
           }
         ],
         "tls": {
           "enabled": true,
           "server_name": "www.cloudflare.com",
           "reality": {
             "enabled": true,
             "handshake": {
               "server": "www.cloudflare.com",
               "server_port": 443
             },
             "private_key": "YOUR_PRIVATE_KEY",
             "short_id": ["YOUR_SHORT_ID"]
           }
         }
       }
     ],
     "outbounds": [
       {
         "type": "direct",
         "tag": "att-ipv6",
         "inet6_bind_address": "YOUR_ATT_IPV6",
         "domain_resolver": {
           "server": "local",
           "strategy": "ipv6_only"
         }
       }
     ],
     "route": {
       "rules": [
         { "action": "resolve", "strategy": "ipv6_only" },
         { "ip_version": 4, "action": "reject" }
       ],
       "final": "att-ipv6"
     }
   }
   ```

   Replace all `YOUR_...` placeholders with your actual values.

5. Start sing-box

   ```bash
   chown sing-box:sing-box /etc/sing-box/config.json
   chmod 600 /etc/sing-box/config.json

   sing-box check -c /etc/sing-box/config.json

   systemctl enable sing-box
   systemctl restart sing-box
   systemctl is-active sing-box
   ```

   Make sure your VPS firewall allows inbound TCP traffic on port 443.

6. Configure Clash Verge Rev

   Create a new local YAML configuration in Clash Verge Rev on Windows:

   ```yaml
   mixed-port: 7897
   allow-lan: false
   mode: rule
   ipv6: true

   proxies:
   - name: ATT-REALITY
       type: vless
       server: YOUR_VPS_IPV4
       port: 443
       uuid: YOUR_UUID
       network: tcp
       tls: true
       servername: www.cloudflare.com
       client-fingerprint: chrome
       flow: xtls-rprx-vision
       reality-opts:
       public-key: YOUR_PUBLIC_KEY
       short-id: YOUR_SHORT_ID

   proxy-groups:
   - name: VPS
       type: select
       proxies:
       - ATT-REALITY

   rules:
   - MATCH,VPS
   ```

   Activate this configuration and select `ATT-REALITY`.

   System Proxy and TUN can both remain disabled. Applications can connect manually through the local proxy at `127.0.0.1:7897`.

7. Verify the Outbound IP

   Run the following command in Windows PowerShell:

   ```powershell
   curl.exe -x http://127.0.0.1:7897 https://api6.ipify.org
   ```

   Expected output: your leased AT&T IPv6 address.

   Alternatively, open the following URL in a browser configured to use the proxy:

   <https://v6.ipinfo.io/json>

   Verified results from this setup:

   | Field   | Result               |
   | ------- | -------------------- |
   | IP      | Configured AT&T IPv6 |
   | ASN     | AS7018               |
   | ISP     | AT&T                 |
   | Country | US                   |
   | Region  | Illinois             |
   | City    | Warrenville          |

   Setup complete.

Final connection path:

`Windows  Clash Verge Rev  VLESS + REALITY  VPS sing-box  AT&T IPv6  Internet`

Note: This configuration enforces IPv6-only outbound connections, so IPv4-only websites may be inaccessible. REALITY and TCP port 443 do not guarantee immunity from network blocking.
