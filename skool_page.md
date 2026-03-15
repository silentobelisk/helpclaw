# 𝗛𝗘𝗟𝗣𝗖𝗟𝗔𝗪 — 𝗬𝗢𝗨𝗥 𝗔𝗜 𝗧𝗥𝗢𝗨𝗕𝗟𝗘𝗦𝗛𝗢𝗢𝗧𝗜𝗡𝗚 𝗔𝗦𝗦𝗜𝗦𝗧𝗔𝗡𝗧

HelpClaw is a repo you download once. When something breaks in OpenClaw, you `cd` into it, open your AI tool, and describe the problem. HelpClaw takes over — it walks you through diagnosing and fixing the issue step by step, like a patient friend who actually knows what they're doing.

No setup. No plugins. No configuration. It just works.

https://github.com/silentobelisk/helpclaw

---

## 𝗧𝗛𝗘 𝗣𝗥𝗢𝗕𝗟𝗘𝗠

When something breaks, you're stuck. You're staring at an error message that means nothing to you. You don't know which log file to check, which config value is wrong, or whether you need to update something. And the longer you sit there guessing, the more frustrated you get.

Some of you have asked for help in the Discord, which is great — but sometimes it's 2am and nobody's online. Or the problem is something simple that would take 30 seconds to fix if you just knew where to look.

That's what HelpClaw is for.

---

## 𝗧𝗛𝗘 𝗙𝗜𝗫

HelpClaw is a folder on your computer that turns any AI coding tool into a dedicated OpenClaw support assistant. It works with Claude Code, Codex, Copilot — whatever you're using.

The magic is simple: modern AI tools automatically read instruction files from whatever directory you're in. HelpClaw puts the right files in the right places so that the moment you open your AI tool inside the folder, it already knows it's a troubleshooting assistant. It knows how to talk to you, what questions to ask, where to look for answers, and how to walk you through fixes.

It also comes with **8 pre-written troubleshooting guides** for the most common problems — gateway won't start, bearer token errors, config syntax issues, etc. These work even if your internet is down, because they're just files on your computer.

---

## 𝗛𝗢𝗪 𝗧𝗢 𝗨𝗦𝗘 𝗜𝗧

Three commands. That's the whole setup.

```
git clone https://github.com/silentobelisk/helpclaw.git
cd helpclaw
claude
```

Replace `claude` with whatever AI tool you use — `codex`, `copilot`, etc.

Then just tell it what's wrong:

> "My gateway won't start and it says bearer token unavailable"

> "I'm getting command not found when I type openclaw"

> "My Discord bot is online but it's not responding to messages"

HelpClaw asks you the right questions, has you run the right commands, and walks you through the fix one step at a time.

---

## 𝗪𝗛𝗔𝗧 𝗛𝗘𝗟𝗣𝗖𝗟𝗔𝗪 𝗗𝗢𝗘𝗦 𝗙𝗢𝗥 𝗬𝗢𝗨

It follows a 5-step process:

1. **Listens first.** It doesn't jump to conclusions. It makes sure it actually understands your problem before suggesting anything.

2. **Tells you exactly what to run.** It won't say "check your logs." It'll give you the exact command to copy-paste and explain what it does in plain English.

3. **Checks offline fixes first, then live docs.** The repo includes verified solutions for the 8 most common problems. If your issue is more unusual, it pulls from the live OpenClaw docs.

4. **Walks you through the fix.** Numbered steps. One thing at a time. Always backs up your settings before changing anything.

5. **Escalates when it can't solve it.** If HelpClaw is stumped, it drafts a help post for you to drop in the Discord — formatted with all the right info so the community can actually help.

---

## 𝗖𝗢𝗠𝗠𝗢𝗡 𝗙𝗜𝗫𝗘𝗦 𝗜𝗡𝗖𝗟𝗨𝗗𝗘𝗗

The `common-fixes/` folder has step-by-step guides for:

- **Gateway won't start** — crashes, port conflicts, bad config, corrupt install
- **Bearer token errors** — auth failures, expired keys, wrong provider
- **Config syntax errors** — bad JSON, missing commas, smart quotes from copy-paste
- **Slash commands not working** — commands not registered or not responding
- **Channel not connecting** — Discord, Telegram, or Slack integration issues
- **"openclaw: command not found"** — PATH issues, installation problems
- **Version mismatch** — outdated version, how to update or downgrade
- **Permission errors** — EACCES, permission denied, sudo issues

These are the problems that come up over and over. Now you have a verified fix for each one sitting right on your computer.

---

## 𝗪𝗛𝗔𝗧 𝗜𝗙 𝗠𝗬 𝗔𝗜 𝗧𝗢𝗢𝗟 𝗜𝗦𝗡'𝗧 𝗪𝗢𝗥𝗞𝗜𝗡𝗚 𝗘𝗜𝗧𝗛𝗘𝗥?

That's the whole point of the `common-fixes/` folder. Those are plain markdown files — you can open them in any text editor or web browser and follow the steps yourself. No AI needed. They're written for humans, not just for the AI to read.

---

## 𝗪𝗢𝗥𝗞𝗦 𝗪𝗜𝗧𝗛 𝗔𝗡𝗬 𝗔𝗜 𝗧𝗢𝗢𝗟

HelpClaw isn't locked to one tool. It works with:

- **Claude Code** — reads `CLAUDE.md`
- **OpenAI Codex** — reads `AGENTS.md`
- **GitHub Copilot** — reads `.github/copilot-instructions.md`
- **Any other AI CLI** that reads instruction files from the working directory

All three files point to the same playbook, so you get the same experience no matter what you use.

---

## 𝗛𝗢𝗪 𝗧𝗢 𝗨𝗣𝗗𝗔𝗧𝗘

When we add new fixes or improve the troubleshooting guides:

```
cd helpclaw
git pull
```

That's it. You're on the latest version.

---

## 𝗡𝗘𝗘𝗗 𝗛𝗘𝗟𝗣 𝗪𝗜𝗧𝗛 𝗛𝗘𝗟𝗣𝗖𝗟𝗔𝗪 𝗜𝗧𝗦𝗘𝗟𝗙?

If something's wrong with HelpClaw or you want to suggest a new common fix, open an issue on the repo or drop a message in the Discord.

---

### 𝗥𝗘𝗦𝗢𝗨𝗥𝗖𝗘𝗦

- HelpClaw repo: https://github.com/silentobelisk/helpclaw
- OpenClaw docs: https://docs.openclaw.ai
- Community Discord: https://discord.gg/clawd
