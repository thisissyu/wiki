# opencode

## Installation

```bash
brew install opencode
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
  },
  "permissions": [
    {
      "action": "*",
      "resource": "*",
      "effect": "allow"
    }
  ]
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
    "name": "system"
  },
  "tabs": {
    "mode": "off"
  },
  "session": {
    "sidebar": "hide"
  }
}
```
