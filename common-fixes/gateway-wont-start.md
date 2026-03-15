# Gateway Won't Start

Your OpenClaw gateway isn't starting, crashes immediately, or shows errors on launch.

## Quick Diagnosis

Run these commands one at a time and check the output:

```
openclaw --version
```

```
openclaw doctor
```

```
tail -50 ~/.openclaw/logs/gateway.log
```

## Most Common Causes

### 1. Config file has a syntax error

A missing comma, extra bracket, or typo in `~/.openclaw/openclaw.json` will prevent the gateway from starting.

**How to check:**
```
cat ~/.openclaw/openclaw.json | python3 -m json.tool
```

If this shows an error like `Expecting ',' delimiter`, your JSON is broken.

**How to fix:**
1. Back up your config first:
   ```
   cp ~/.openclaw/openclaw.json ~/.openclaw/openclaw.json.bak
   ```
2. Open the file:
   ```
   # Mac:
   open ~/.openclaw/openclaw.json
   # Linux:
   nano ~/.openclaw/openclaw.json
   ```
3. Look at the line number mentioned in the error. Common issues:
   - Missing comma between fields
   - Extra comma after the last item in a list
   - Missing closing `}` or `]`
   - Curly/smart quotes instead of straight quotes (copy-paste from a website can cause this)
4. Fix the issue, save, and try starting again:
   ```
   openclaw gateway start
   ```

### 2. Port already in use

If you see something like `EADDRINUSE` or `port already in use` in the logs:

```
lsof -i :3000
```

(Replace `3000` with whatever port your gateway uses.)

If something else is using that port, either stop it or change the port in your config.

### 3. Missing or invalid bearer token

See `bearer-token-error.md` for detailed steps.

### 4. Node.js version too old

OpenClaw requires Node.js 18 or newer. Check your version:
```
node --version
```

If it's below v18, update Node.js:
```
# Using nvm (recommended):
nvm install 20
nvm use 20
```

### 5. Corrupted installation

If nothing else works, try a clean reinstall:
```
npm install -g openclaw@latest
```

Then try starting the gateway again:
```
openclaw gateway start
```

## Still stuck?

Check the full troubleshooting docs: https://docs.openclaw.ai/gateway/troubleshooting.md

Or ask in the community Discord: https://discord.gg/clawd
