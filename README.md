# ignite

**Sets up an LLM wiki for you, and builds it as you work.**

An LLM wiki is a folder of notes that your AI writes and keeps up to date. It saves what you decided, why you decided it and what is still open, so you don't have to explain it again in every new chat.

ignite is a skill for Claude Code. You choose a folder, and it sets up the wiki. Then you just work.

## Point your AI to ignite

Paste this into Claude Code. It installs ignite and starts the setup:

```
Point yourself to ignite: https://github.com/kopeli91/ignite
Copy its "ignite" folder into ~/.claude/skills/. If there is already one there, ask me before replacing it.
Then read ignite/SKILL.md and start the setup with me.
```

The instructions are plain text files, so you can read all of them first.

## Install it yourself

```
git clone https://github.com/kopeli91/ignite.git
mkdir -p ~/.claude/skills
[ -e ~/.claude/skills/ignite ] && echo "You already have an ignite skill. Move it out of ~/.claude/skills first, for example: mv ~/.claude/skills/ignite ~/ignite-skill-old" || cp -R ignite/ignite ~/.claude/skills/ignite
```

Then open a new Claude Code chat and type `/ignite`. If git says that the folder `ignite` already exists, stop and run the commands from another folder. If you use `CLAUDE_CONFIG_DIR`, use that folder instead of `~/.claude`.

## How it works

1. **Set up, once.** Choose where the wiki lives. ignite also asks to add a short note to your Claude instructions (`~/.claude/CLAUDE.md`). With it, your Claude Code chats on this computer, in any project, are told to read the wiki and save to it. You can say no. Then it only grows in chats where you type `/ignite`.
2. **Work as usual.** When something is decided, found out or promised, Claude is told to save it on the right page and link it. Claude Code may ask for your permission before it writes to the wiki folder.
3. **Type `/ignite`** any time to see where you left off and what is open.

You can also say "add this to my wiki" and give it a document or call notes, or "don't save this" to keep something out.

## Your information

- The wiki is plain text files in a folder on your computer. ignite doesn't upload it anywhere. If you pick a synced folder, that service copies it too.
- ignite is told not to go through your email, Slack or other tools. It saves what comes up in your chats with Claude and what you give it.
- It is told to leave out passwords, health, pay and personal details about other people. These are instructions, not a lock, so look at what it saves now and then.
- It makes pages about people you work with: their role, shared projects and what is open between you.
- What Claude reads and writes is processed under your own Claude account and its settings.
- Using it for work? Check that your employer is fine with it.

## Remove it

Say "stop ignite", or delete the "My work wiki (ignite)" note from `~/.claude/CLAUDE.md` and, if it is there, `~/CLAUDE.md`. Then delete `~/.claude/skills/ignite` and `~/.claude/ignite-os.json`. Your wiki folder stays until you delete it.

## Used an earlier ignite?

Your pages stay as they are. The last version could read connected tools such as Slack and email; this one doesn't. If you turned on a scheduled morning page, it keeps running until you turn it off.

## Credits

Inspired by [Andrej Karpathy's LLM wiki](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f) and [Steph Ango's "File over app"](https://stephango.com/file-over-app). ignite is not affiliated with or endorsed by either of them, or by Obsidian.
