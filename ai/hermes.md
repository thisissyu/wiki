# hermes

> Ref: https://github.com/nousresearch/hermes-agent

## Installation

```bash
curl -fsSL https://hermes-agent.nousresearch.com/install.sh | bash
```

## Configuration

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
        "$vnc_root/usr/bin/x11vnc" -localhost -rfbport 5901 \
        -rfbauth "$HOME/.vnc/passwd" -forever
' sh "$runtime" "$vnc_root"
```
