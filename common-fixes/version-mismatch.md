# Version Mismatch

You're running an older version of OpenClaw and things aren't working as expected, or you're seeing errors that mention version incompatibility.

## Check Your Version

```
openclaw --version
```

## Check the Latest Version

Visit: https://github.com/openclaw/openclaw/releases

Or run:
```
npm view openclaw version
```

## How to Update

### Standard update

```
npm install -g openclaw@latest
```

If you get a permissions error:
```
sudo npm install -g openclaw@latest
```

### Verify the update worked

```
openclaw --version
```

This should now show the latest version.

### Restart the gateway after updating

```
openclaw gateway restart
```

## Common Version-Related Issues

### Features from the course aren't available

The course materials may reference features from a newer version. If a command or config field doesn't exist, update first — it's the most common fix.

### Config format changed between versions

Occasionally, a major update changes the config format. After updating, run:
```
openclaw doctor
```

If it reports config issues, check the release notes for migration steps. The release notes are at: https://github.com/openclaw/openclaw/releases

### Skills not working after update

If skills stop working after an update, the skill format may have changed. Re-download the latest versions of your skills from the course materials.

### Downgrading (if the update broke things)

If the update made things worse, you can go back:
```
npm install -g openclaw@<previous-version>
```

Replace `<previous-version>` with the version number you had before (e.g., `openclaw@1.2.3`).

Then restart:
```
openclaw gateway restart
```

## Still stuck?

- Release notes: https://github.com/openclaw/openclaw/releases
- Community Discord: https://discord.gg/clawd
