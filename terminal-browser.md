# terminal-browser

> Ref: https://github.com/zenbu-labs/terminal-browser

## Usage

```bash
# Basic usage:
terminal-browser
terminal-browser open https://google.com

# Access a remote development website:
terminal-browser open --ssh user@192.168.31.125 http://localhost:3000

# Browse the internet through a remote server (Uses the remote server's internet connection instead of local):
terminal-browser open --ssh user@192.168.31.125 https://google.com

# Manage browser instances:
terminal-browser ls

# Transparent browser background:
terminal-browser open --transparent https://google.com

# Open the browser in a split pane:
terminal-browser --split right

# Upgrade terminal-browser:
terminal-browser upgrade
```
