# Slash Commands Not Working

Your slash commands (like `/ask`, `/help`, etc.) aren't responding or aren't showing up in your chat app.

## Quick Diagnosis

1. **Is the gateway running?**
   ```
   openclaw gateway status
   ```
   If it says "stopped" or gives an error, start it first:
   ```
   openclaw gateway start
   ```

2. **Check which commands are registered:**
   ```
   openclaw commands list
   ```
   If your command isn't in the list, it's not registered yet.

## Common Causes

### 1. Gateway isn't running

Slash commands only work when the gateway is active. Make sure it's running (see above).

### 2. Command not registered with your chat platform

After adding a command in your OpenClaw config, you may need to sync it with your chat platform:
```
openclaw commands sync
```

For Discord specifically, slash commands can take up to an hour to propagate. If you just added one, wait a bit and try again.

### 3. Bot doesn't have the right permissions

**Discord:**
- Go to your Discord server settings > Integrations
- Find your bot and make sure it has permission to use slash commands in the channel you're testing in
- The bot needs the `applications.commands` scope — if it doesn't have it, you'll need to re-invite it with the correct permissions

**Slack:**
- Check that your Slack app has the `commands` scope
- Reinstall the app to your workspace if you recently changed scopes

**Telegram:**
- Make sure you ran `/setcommands` with BotFather to register the commands

### 4. Wrong channel or wrong bot

Double-check that you're typing the command in a channel where the bot is active. Check your config:
```
# Mac:
open ~/.openclaw/openclaw.json
# Linux:
nano ~/.openclaw/openclaw.json
```
Look at the `channels` section and make sure the channel name/ID matches where you're trying to use the command.

### 5. Command prefix conflict

If you're using a prefix like `!` instead of `/`, make sure your config matches what you're typing. Check the `commandPrefix` field in your config.

### 6. Config hasn't been reloaded

If you recently changed your config, restart the gateway:
```
openclaw gateway restart
```

## Testing a Command

Try running the command directly through OpenClaw to see if the issue is with OpenClaw or with the chat platform:
```
openclaw run "your command name" --test
```

If it works here but not in your chat app, the issue is with the chat platform integration, not with OpenClaw itself.

## Still stuck?

- Check the docs: https://docs.openclaw.ai/help/faq.md
- Ask in the community Discord: https://discord.gg/clawd
