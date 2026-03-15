# "openclaw: command not found"

Your terminal doesn't recognize the `openclaw` command. This means either OpenClaw isn't installed, or your system can't find where it's installed.

## Quick Fix Attempts

### 1. Check if it's installed at all

```
npm list -g openclaw
```

If this shows `(empty)` or an error, OpenClaw isn't installed. Jump to "Install OpenClaw" below.

If it shows a version number, OpenClaw IS installed but your system can't find it. Jump to "Fix Your PATH" below.

### 2. Try the full path

Sometimes the command works with the full path even when the short version doesn't:
```
npx openclaw --version
```

If this works, it's a PATH issue (see below).

## Install OpenClaw

```
npm install -g openclaw@latest
```

If you get a permissions error, try:
```
sudo npm install -g openclaw@latest
```

After installing, verify it works:
```
openclaw --version
```

## Fix Your PATH

If OpenClaw is installed but `openclaw` still says "command not found", your PATH (the list of places your computer looks for commands) doesn't include where npm installed it.

### Step 1: Find where npm puts global packages

```
npm root -g
```

This will show something like `/usr/local/lib/node_modules`. The binary is in the `bin` folder next to it (e.g., `/usr/local/bin`).

### Step 2: Check if that location is in your PATH

```
echo $PATH
```

Look for the path from Step 1 in the output. If it's not there, you need to add it.

### Step 3: Add it to your PATH

**If you use zsh (default on Mac):**
```
echo 'export PATH="$(npm root -g)/../bin:$PATH"' >> ~/.zshrc
source ~/.zshrc
```

**If you use bash:**
```
echo 'export PATH="$(npm root -g)/../bin:$PATH"' >> ~/.bashrc
source ~/.bashrc
```

### Step 4: Verify

Open a **new** terminal window and try:
```
openclaw --version
```

## Using nvm?

If you use nvm (Node Version Manager), make sure you're using the same Node version where you installed OpenClaw:

```
nvm list
```

Look for the version with the arrow (`->`) — that's your active version. If you installed OpenClaw on a different version, switch to it:
```
nvm use 20
```

Or reinstall OpenClaw on your current version:
```
npm install -g openclaw@latest
```

## Still stuck?

Ask in the community Discord: https://discord.gg/clawd
