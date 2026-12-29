# antigravity-cli

## Configuration

`~/.gemini/antigravity-cli/settings.json`

### Allow all permission

```json
{
  "toolPermission": "always-proceed",
  "agentMode": "accept-edits",
  "allowNonWorkspaceAccess": true,
  "artifactReviewPolicy": "always-proceed",
  "permissions": {
    "allow": [
      "read_file(*)",
      "write_file(*)",
      "read_url(*)",
      "execute_url(*)",
      "download_url(*)",
      "command(*)",
      "mcp(*)"
    ],
    "ask": [],
    "deny": []
  }
}
```

### Scroll mode

```json
{
  "altScreenMode": "always"
}
```

### Tips

```json
{
  "showTips": false
}
```
