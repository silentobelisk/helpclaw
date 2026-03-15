# Permissions Errors

You're seeing errors like "permission denied", "EACCES", "operation not permitted", or commands that only work with `sudo`.

## Common Scenarios

### 1. "EACCES" when installing OpenClaw globally

```
npm ERR! Error: EACCES: permission denied
```

**Quick fix:**
```
sudo npm install -g openclaw@latest
```

**Better long-term fix — use nvm so you never need sudo for npm:**
1. Install nvm:
   ```
   curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/master/install.sh | bash
   ```
2. Close and reopen your terminal
3. Install Node through nvm:
   ```
   nvm install 20
   nvm use 20
   ```
4. Now install OpenClaw (no sudo needed):
   ```
   npm install -g openclaw@latest
   ```

### 2. "Permission denied" when accessing config or logs

```
permission denied: /Users/you/.openclaw/openclaw.json
```

Your OpenClaw folder or files have wrong ownership (this can happen if you ran OpenClaw with `sudo` at some point).

**Fix:**
```
sudo chown -R $(whoami) ~/.openclaw
```

(This changes the ownership of the `.openclaw` folder and everything in it back to your user account.)

### 3. "Permission denied" when starting the gateway

If the gateway can't start because of permissions:

1. Check who owns the OpenClaw files:
   ```
   ls -la ~/.openclaw/
   ```
   If any files show `root` as the owner instead of your username, fix it:
   ```
   sudo chown -R $(whoami) ~/.openclaw
   ```

2. Check if the gateway log file is writable:
   ```
   touch ~/.openclaw/logs/gateway.log
   ```
   If this fails, fix permissions on the logs folder:
   ```
   sudo chown -R $(whoami) ~/.openclaw/logs
   ```

### 4. Port permission denied (ports below 1024)

If your gateway is configured to use a port below 1024 (like port 80 or 443), you'll need elevated permissions. The easiest fix is to use a higher port number:

1. Open your config:
   ```
   # Mac:
   open ~/.openclaw/openclaw.json
   # Linux:
   nano ~/.openclaw/openclaw.json
   ```
2. Change the port to something above 1024, like `3000` or `8080`
3. Restart:
   ```
   openclaw gateway restart
   ```

### 5. File system permissions on Mac

If you're on Mac and getting permissions errors in specific folders, check if your terminal app has "Full Disk Access":

1. Open System Settings > Privacy & Security > Full Disk Access
2. Find your terminal app (Terminal, iTerm2, etc.) and make sure it's enabled

## Prevention

- **Never run OpenClaw with `sudo`** unless you're doing the initial `npm install -g`. Running the gateway as root can create files that your normal user can't access later.
- **Use nvm** to manage Node.js so you don't need sudo for npm installs.

## Still stuck?

Ask in the community Discord: https://discord.gg/clawd
