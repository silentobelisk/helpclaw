# Bearer Token Error

You're seeing an error like "bearer token unavailable", "invalid bearer token", "authentication failed", or the gateway won't connect to your AI provider.

## What's a bearer token?

A bearer token is like a password that lets OpenClaw talk to your AI provider (Anthropic, OpenAI, etc.). Without it, OpenClaw can't send or receive messages.

## How to Fix

### Step 1: Back up your config

```
cp ~/.openclaw/openclaw.json ~/.openclaw/openclaw.json.bak
```

### Step 2: Open your config file

```
# Mac:
open ~/.openclaw/openclaw.json
# Linux:
nano ~/.openclaw/openclaw.json
```

### Step 3: Find the bearer token field

Look for a line like:
```json
"bearerToken": ""
```
or
```json
"bearerToken": "sk-old-token-here"
```

### Step 4: Get a fresh token

- **Anthropic (Claude):** Go to https://console.anthropic.com/settings/keys and create a new key
- **OpenAI:** Go to https://platform.openai.com/api-keys and create a new key

### Step 5: Paste it in

Replace the empty or old value with your new key:
```json
"bearerToken": "sk-ant-your-new-key-here"
```

Make sure:
- The key is inside straight double quotes `"` (not curly quotes)
- There are no extra spaces before or after the key
- There's a comma after the line if more fields follow it

### Step 6: Save and restart

Save the file, then restart the gateway:
```
openclaw gateway restart
```

### Step 7: Verify

```
openclaw gateway status
```

You should see "running" — if so, you're all set!

## Common Gotchas

- **Copied the key wrong:** API keys are long and easy to miss a character. Re-copy it from the provider dashboard.
- **Key has expired or been revoked:** Generate a brand new one.
- **Wrong provider key:** If you're using Anthropic models, you need an Anthropic key — not an OpenAI one (and vice versa).
- **Environment variable conflict:** If you also have `ANTHROPIC_API_KEY` or `OPENAI_API_KEY` set in your shell profile, they may be overriding your config. Check with:
  ```
  echo $ANTHROPIC_API_KEY
  echo $OPENAI_API_KEY
  ```

## Still stuck?

Ask in the community Discord: https://discord.gg/clawd
