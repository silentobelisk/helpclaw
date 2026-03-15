# Channel Not Connecting

Your Discord, Telegram, or Slack channel isn't connecting to OpenClaw, or messages aren't being received/sent.

## Quick Diagnosis

```
openclaw gateway status
```

```
openclaw doctor
```

Check the gateway logs for connection errors:
```
tail -50 ~/.openclaw/logs/gateway.log
```

## By Platform

### Discord

**Bot not responding at all:**
1. Check that your bot token is correct in the config:
   ```
   # Mac:
   open ~/.openclaw/openclaw.json
   # Linux:
   nano ~/.openclaw/openclaw.json
   ```
   Look for the Discord section and verify the `token` field.

2. Make sure the bot is online in your Discord server. Check the member list — it should show as online (green dot).

3. Verify the bot has these permissions in the channel:
   - Read Messages
   - Send Messages
   - Use Slash Commands (if using slash commands)
   - Read Message History

4. Re-invite the bot if needed. Go to the Discord Developer Portal > your app > OAuth2 > URL Generator. Select the `bot` and `applications.commands` scopes, add the permissions above, and use the generated URL.

**Bot is online but ignoring messages:**
- Check that the channel ID in your config matches the channel you're testing in
- Make sure the bot has permission to read messages in that specific channel
- Check if you have a message filter or prefix configured that's filtering out your messages

### Telegram

**Bot not responding:**
1. Verify your bot token from BotFather is correct in the config
2. Make sure you've started a conversation with the bot (send `/start`)
3. Check that the bot hasn't been blocked or deleted

**Bot responds in DMs but not in groups:**
- Add the bot to the group as an admin
- Disable "Group Privacy" mode via BotFather: send `/setprivacy` and choose "Disable"

### Slack

**Bot not responding:**
1. Verify your Slack Bot Token (starts with `xoxb-`) and App Token (starts with `xapp-`) are correct
2. Make sure the bot is installed to your workspace
3. Check that the bot has been invited to the channel: type `/invite @your-bot-name` in the channel
4. Verify these OAuth scopes are enabled:
   - `chat:write`
   - `channels:history` (or `groups:history` for private channels)
   - `app_mentions:read`

## General Troubleshooting

### Config looks right but still not connecting

1. **Restart the gateway:**
   ```
   openclaw gateway restart
   ```

2. **Check for firewall/network issues:**
   ```
   curl -s https://discord.com/api/v10/gateway | python3 -m json.tool
   ```
   If this times out or fails, you have a network issue — not an OpenClaw issue.

3. **Check for version issues:**
   ```
   openclaw --version
   ```
   Compare against the latest release. Older versions may have bugs with certain platforms.

### Multiple channels configured

If you have multiple channels and only some are working, the working ones confirm your setup is mostly correct. Compare the config of a working channel with the broken one — look for typos or missing fields.

## Still stuck?

- Discord setup docs: https://docs.openclaw.ai/gateway/configuration-reference.md
- Community Discord: https://discord.gg/clawd
