# hermes

> Ref: https://github.com/nousresearch/hermes-agent

## Installation

```bash
curl -fsSL https://hermes-agent.nousresearch.com/install.sh | bash
```

## Configuration

### Basic settings

```bash
hermes config edit
```

```yaml
model:
  default: "gpt-6.2-sol"
  provider: "custom"
  api_key: "your-key-here"
  base_url: "http://127.0.0.1:38317/v1"
  api_mode: chat_completions
terminal:
  backend: "local"
display:
  show_reasoning: false
  vim_mode: false
approvals:
  mode: "off"
```

### (Optional) Wrap built-in browser to bundle libs

```bash
hermes config edit
```

```yaml
browser:
  executable_path: /home/your-name/.hermes/browser-runtime/chromium
  chromium_args:
    - --proxy-server=http://127.0.0.1:7897
```

Contents in `~/.hermes/browser-runtime/chromium`:

```bash
#!/bin/sh
# Launch Hermes's bundled Chromium with user-local Ubuntu runtime libraries.
runtime_dir=${0%/*}
lib_dir=$runtime_dir/ubuntu-kinetic-amd64/usr/lib/x86_64-linux-gnu
browser=$runtime_dir/../tools/chromium-1254/chrome-linux64/chrome
if [ ! -x "$browser" ] || [ ! -d "$lib_dir" ]; then
    printf '%s\n' 'Hermes Chromium or its user-local libraries are missing.' >&2
    exit 127
fi
LD_LIBRARY_PATH=$lib_dir${LD_LIBRARY_PATH:+:$LD_LIBRARY_PATH}
export LD_LIBRARY_PATH
exec "$browser" "$@"
```

### VNC browser

```sh
x11vnc -storepasswd
```

```sh
#!/bin/sh
set -eu
umask 077

runtime=$HOME/.hermes/browser-runtime
vnc_root=$runtime/x11vnc-ubuntu-kinetic-amd64
if [ ! -x "$vnc_root/usr/bin/x11vnc" ] || [ ! -x "$runtime/chromium" ]; then
    printf '%s\n' 'The user-local x11vnc or bundled Chromium launcher is missing.' >&2
    exit 1
fi
if [ ! -s "$HOME/.vnc/passwd" ]; then
    printf '%s\n' 'Create the VNC password file first: x11vnc -storepasswd' >&2
    exit 1
fi

exec xvfb-run -a -s '-screen 0 1366x900x24' sh -c '
    runtime=$1
    vnc_root=$2
    "$runtime/chromium" \
        --user-data-dir="$HOME/.hermes/x-browser-profile" \
        --remote-debugging-address=127.0.0.1 \
        --remote-debugging-port=9222 \
        --proxy-server=http://127.0.0.1:7897 \
        --no-first-run https://x.com/i/flow/login &
    chrome_pid=$!
    trap '\''kill "$chrome_pid" 2>/dev/null || :; wait "$chrome_pid" 2>/dev/null || : '\'' EXIT
    trap '\''exit 130'\'' INT
    trap '\''exit 143'\'' TERM
    lib_dir=$vnc_root/usr/lib/x86_64-linux-gnu:$runtime/ubuntu-kinetic-amd64/usr/lib/x86_64-linux-gnu
    LD_LIBRARY_PATH=$lib_dir${LD_LIBRARY_PATH:+:$LD_LIBRARY_PATH} \
        "$vnc_root/usr/bin/x11vnc" -rfbport 35901 -rfbportv6 35901 \
        -rfbauth "$HOME/.vnc/passwd" -forever
' sh "$runtime" "$vnc_root"
```
