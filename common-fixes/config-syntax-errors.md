# Config Syntax Errors

Your OpenClaw config file (`~/.openclaw/openclaw.json`) has a formatting problem that's preventing OpenClaw from reading it.

## Symptoms

- Gateway won't start
- Error messages mentioning "JSON", "parse", "unexpected token", or "syntax error"
- `openclaw doctor` reports config issues

## How to Check

Run this to validate your config file:
```
cat ~/.openclaw/openclaw.json | python3 -m json.tool
```

If the file is valid, it'll print the contents neatly formatted. If it's broken, it'll show an error pointing to the problem.

## Most Common Mistakes

### Missing comma
```json
{
  "name": "my-agent"
  "model": "claude"
}
```
**Fix:** Add a comma after every field except the last one:
```json
{
  "name": "my-agent",
  "model": "claude"
}
```

### Extra comma (trailing comma)
```json
{
  "name": "my-agent",
  "model": "claude",
}
```
**Fix:** Remove the comma after the last field:
```json
{
  "name": "my-agent",
  "model": "claude"
}
```

### Curly/smart quotes instead of straight quotes
```json
{
  "name": "my-agent"
}
```
**Fix:** Replace with straight double quotes:
```json
{
  "name": "my-agent"
}
```
This often happens when you copy-paste from a website, Google Doc, or chat message. Re-type the quotes manually in your text editor.

### Missing closing bracket
```json
{
  "channels": [
    { "name": "general" }
}
```
**Fix:** Add the missing `]`:
```json
{
  "channels": [
    { "name": "general" }
  ]
}
```

### Comments in JSON
JSON does NOT support comments. If you added `// this is a comment`, remove it.

## How to Fix

1. **Back up first:**
   ```
   cp ~/.openclaw/openclaw.json ~/.openclaw/openclaw.json.bak
   ```

2. **Open the file:**
   ```
   # Mac:
   open ~/.openclaw/openclaw.json
   # Linux:
   nano ~/.openclaw/openclaw.json
   ```

3. **Find and fix the error** using the hints above.

4. **Validate again:**
   ```
   cat ~/.openclaw/openclaw.json | python3 -m json.tool
   ```

5. **Restart the gateway:**
   ```
   openclaw gateway restart
   ```

## Nuclear Option: Start Fresh

If the config is really messed up and you want to start over:
```
mv ~/.openclaw/openclaw.json ~/.openclaw/openclaw.json.broken
openclaw init
```
This creates a fresh default config. You'll need to re-enter your settings (bearer token, channels, etc.) but at least it'll be valid JSON.

## Still stuck?

Ask in the community Discord: https://discord.gg/clawd
