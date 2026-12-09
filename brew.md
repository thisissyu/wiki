# brew

## Install without sudo

```bash
HTTP_PROXY=http://127.0.0.1:7890 HTTPS_PROXY=http://127.0.0.1:7890 HOMEBREW_NO_SUDO=1 /bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)" -- --path "$HOME/.linuxbrew"
```

## services

```bash
brew service -h
brew services list
brew services status xxx
brew services start xxx
brew services restart xxx
brew services log xxx
brew services info xxx
brew services stop xxx
brew services kill xxx
```
