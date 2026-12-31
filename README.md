# ignite

**Turns your work into a wiki, and helps you move insights forward.**

ignite is a skill for Claude. It reads the tools you connect, builds a linked wiki on your computer, and gives you one short page to start the day: what needs you today, what changed, where you left off and where to start.

## What happens the first time

1. **Agree.** Three questions: where your wiki is stored, what Claude can read, and what is off limits.
2. **Demo.** You see your last 7 days on screen before anything from them is saved, and correct what's wrong.
3. **Build.** Choose 7, 30 or 90 days. Your wiki fills up page by page: calls, decisions, open items, projects and people, all linked.
4. **Mornings.** Get the page every day, or only when you type `ignite`.

Already using the earlier ignite? Your pages stay as they are, and nothing new is read until you say yes. You'll be offered the new setup once.

## Point your AI to ignite

Paste this into Claude Code. It installs ignite and starts the setup:

```
Point yourself to ignite: https://github.com/kopeli91/ignite
Copy its "ignite" folder into ~/.claude/skills/. If there is already one there, ask me before replacing it.
Then read ignite/SKILL.md and start the setup with me.
```

After that, type `/ignite` in a new chat to start your day. ignite is made for Claude and has only been tested there. The instructions are plain text files, so you can read all of them first.

## Install it yourself

**Claude Code**
```
git clone https://github.com/kopeli91/ignite.git
mkdir -p ~/.claude/skills
cp -R ignite/ignite ~/.claude/skills/
```
Then type `/ignite`.

**Claude app:** zip the `ignite/` folder and upload it as a skill in your settings.

Connect the tools you want first. ignite works with whichever you have and tells you what it couldn't read.

- **Your work:** Slack or Teams, email, calendar, meeting notes, documents, and tasks in Linear, Asana or Jira
- **Your numbers (optional):** Google Ads, Meta Ads, BigQuery and HubSpot. You choose which numbers matter, and ignite tells you when they move.

Each tool needs its own connection to Claude first. ignite uses the connections you have; it doesn't come with any.

## Your information

- The wiki is plain files in a folder on your computer. You can also keep a private copy in Google Drive or a private GitHub repo.
- ignite is instructed to only read your sources, never to send messages or change them. That includes budgets, campaigns, tables and contacts. For ad accounts, databases and CRMs, connect with read-only access if you can. Claude asks for permission to use tools, and you can decline.
- What Claude reads is processed under your own Claude account and its settings, and what it shows you, including the demo, stays in that chat's history.
- Using it for work? Check that your employer is fine with it.

## Good to know

- Every morning at a set time needs a paid Claude plan, connected tools and an online copy. Typing `ignite` works without them.
- On the web you can try the 7-day demo. To build and keep a wiki, use the desktop app or Claude Code.
- [Obsidian](https://obsidian.md) is optional. Open the wiki folder in it to browse your pages and see how they connect.

## The ideas behind it

- [LLM Knowledge Bases](https://x.com/karpathy/status/2039805659525644595) and the [LLM Wiki](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f) by Andrej Karpathy
- [File over app](https://stephango.com/file-over-app) by Steph Ango

Inspired by their published work. Not affiliated with or endorsed by either of them.
