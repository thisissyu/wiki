# opencode

## Installation

```bash
brew install opencode
```

### Install from source without sudo

```bash
# 1. Find the latest version
VERSION="$(curl -fsSL https://opencode.ai/update/api/latest/cli/npm | jq -r '.version')"
# {"channel":"latest","name":"cli","distribution":"npm","version":"2.5.1",...}

# 2. Download the platform tarball and drop the binary in place
mkdir -p "$HOME/.vocal/opencode/bin"
curl -fsSL -o /tmp/oc-cli.tgz https://registry.npmjs.org/@opencode/cli-linux-x64/-/cli-linux-x64-"$VERSION".tgz
tmp=$(mktemp -d /tmp/oc-extract.XXXXXX)
tar -xzf /tmp/oc-cli.tgz -C "$tmp"
install -m 755 "$tmp/package/bin/opencode" "$HOME/.vocal/opencode/bin/opencode"
rm -rf "$tmp" /tmp/oc-cli.tgz

# 3. Verify
opencode --version
```

## Configuration

### Model settings

> Ref: <https://opencode.ai/docs/providers/#custom>

```bash
mkdir -p ~/.config/opencode
vim ~/.config/opencode/opencode.json
```

```json
{
  "$schema": "https://opencode.ai/config.json",
  "permissions": [
    {
      "action": "*",
      "resource": "*",
      "effect": "allow"
    }
  ],
  "model": "my-provider/my-model-id",
  "providers": {
    "my-provider": {
      "name": "my-provider",
      "package": "@opencode/ai/providers/openai-compatible",
      "settings": {
        "baseURL": "https://your-api.example.com/v1",
        "apiKey": "{env:CUSTOM_API_KEY}"
      },
      "models": {
        "my-model-id": {
          "name": "My Model Name"
        }
      }
    }
  }
}
```

```bash
opencode service restart
```

### Basic settings

```bash
vim ~/.config/opencode/cli.json
```

```bash
{
  "$schema": "https://opencode.ai/v2/cli.json",
  "keybinds": {
    "session.background": "none",
    "command.palette.show": "none",
    "input.move.up": "up,ctrl+p",
    "input.move.down": "down,ctrl+n",
    "session.first": "none",
    "prompt.editor": "ctrl+g"
  },
  "theme": {
    "name": "catppuccin-frappe"
  },
  "tabs": {
    "mode": "off"
  },
  "session": {
    "sidebar": "hide"
  }
}
```
