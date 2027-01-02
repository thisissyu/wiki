# pi

> Ref: <https://github.com/earendil-works/pi>

## Installation

```bash
brew install pi-coding-agent
```

## Configuration

### Set model

1. Set models

   ```bash
   mkdir -p ~/.pi/agent
   vim ~/.pi/agent/models.json
   ```

   ```json
   {
     "providers": {
       "my-provider": {
         "baseUrl": "https://your-api.example.com/v1",
         "apiKey": "$MY_API_KEY",
         "api": "openai-completions",
         "models": [
           {
             "id": "model-a",
             "name": "Model A"
           },
           {
             "id": "model-b",
             "name": "Model B"
           },
           {
             "id": "model-c",
             "name": "Model C"
           }
         ]
       }
     }
   }
   ```

2. Set default model

   ```bash
   vim ~/.pi/agent/settings.json
   ```

   ```json
   {
     "defaultProvider": "my-provider",
     "defaultModel": "your-model-id",
     "defaultThinkingLevel": "medium"
   }
   ```
