# Setup

Four stages: Agree, Demo, Build, Mornings. One screen per message, one question per screen. Save progress in `~/.claude/ignite-os.json` after each answer so setup can continue if it is interrupted:

```json
{ "version": 2, "setup": "in progress", "stage": "agree-2",
  "user": { "name": "", "role": "" }, "wiki_path": "",
  "storage": { "type": "drive | github | local", "location": "" },
  "sources": { "slack": "ok | failed | skipped" }, "off_limits": [],
  "numbers": [{ "name": "", "tool": "", "where": "" }], "corrections": [], "days": 30,
  "mornings": { "type": "schedule | on demand", "time": "" } }
```

Stages, in order: `agree-1`, `agree-2`, `numbers` (only if they chose number tools), `agree-3`, `demo`, `days`, `build`, `mornings`. Then `"setup": "done"`.

Coming from version 1: keep `user` and `wiki_path`, and never overwrite an existing page.

Take the name from the connected accounts or the computer and confirm it in passing. Don't spend a question on it. Work out the role from the demo, confirm it there, and save it.

## Welcome (before any question)

Show this, as is:

```
WELCOME TO IGNITE
I'll turn your work into a wiki, and help you move insights forward.

  YOU CONNECT        I READ AND SORT       YOUR WIKI

  Slack      ──┐                      ┌──  Calls
  Email        │                      ├──  Decisions
  Calendar     ├──►  each source  ────┼──  Open items
  Meetings     │      read once       ├──  Projects
  Documents    │                      └──  People
  Numbers*   ──┘
                                            │
                                            ▼
                                    YOUR MORNING PAGE
                                    today, what changed,
                                    where you left off

  * optional: Google Ads, Meta Ads, BigQuery, HubSpot

  STORED     on your computer, plus a private online copy if you want
  I NEVER    send messages or change your sources

► 1 AGREE        2 DEMO          3 BUILD         4 MORNINGS
  3 questions    your last       your wiki,      ready every day,
                 7 days          page by page    if you want it
```

Then one line, with the links: the method comes from [Andrej Karpathy's LLM wiki](https://x.com/karpathy/status/2039805659525644595) and [Steph Ango's "File over app"](https://stephango.com/file-over-app). Not affiliated with or endorsed by either. On a computer with a browser, offer to open `assets/proof.html` to see both. Don't open it unasked.

Repeat the four-stage line on every later screen, with the current stage marked and earlier answers ticked.

## 1 Agree

**Question 1 of 3: where should your wiki be stored?**
1. This computer + Google Drive (suggested): a private copy in your Drive.
2. This computer + private GitHub: a private copy in your own repo.
3. This computer only: nothing is copied online.

For 1 and 2, say that an online copy is what lets a morning page be ready before the laptop is open. If this is work information, say in one line that they should use an account their employer allows. Then follow `storage.md`. Default folder `~/ignite-wiki`; accept any other. If the folder already has files, don't overwrite them: ask to use it as it is or pick another name.

**Question 2 of 3: what can I read?** Show this list, with "connected" or "not connected yet" after each one:

```
YOUR WORK
  1  Slack or Teams     who is waiting on you, what you promised
  2  Email              replies you owe, deadlines
  3  Calendar           your calls and what is coming up
  4  Meeting notes      what was decided, and why
  5  Documents          what you worked on
  6  Tasks              Linear, Asana, Jira: what is due or stuck

YOUR NUMBERS (optional)
  7  Google Ads         spend, results, cost per result
  8  Meta Ads           spend, results, cost per result
  9  BigQuery           the tables you name
 10  HubSpot            deals and stages, as totals
```

They answer with numbers, such as "1, 2, 3, 7". "All" means every connected one. Another tool of the same kind is fine too: TikTok Ads, Snowflake, Salesforce. Say that ad accounts, databases and CRMs are only read, never changed.

Then test each chosen one with a small real read and show the result as ✓ or ✗ per source. A connector being listed does not mean it works. For one that isn't connected or gives a ✗, give the one step that would fix it, and say we can go on without it and add it any time with "add <source>". If no source works, stop here and help connect one.

**Only if they chose number tools: which numbers matter most to you?** Suggest up to 3 from what the tools hold, such as signups, cost per signup or deals won. For each, save where it lives in `numbers`: the account and the conversion, the table and column, or the pipeline. If there is more than one account, ask which. For BigQuery, ask for the table names; don't search through everything. This is a follow-up to question 2, so don't count it as a new one.

**Question 3 of 3: is anything off limits?**
1. Private direct messages
2. HR, pay and health
3. Personal events and email
4. Specific channels or people
5. Nothing

Suggest 1, 2 and 3. Several answers are fine. Number 2 means information about a person's pay, performance, health, leave or contract. A normal work decision, such as how many people a team will hire, is not covered. When unsure, leave it out and ask.

## 2 Demo: your last 7 days

Follow `sources.md` for the last 7 days. Show it on screen under the heading "Your last 7 days", and say **nothing is saved yet**. Save nothing except the settings file. At most 5 items per part, each with a link:

1. You're working on
2. Waiting on you
3. You promised
4. You're waiting on
5. Decided, and why
6. Coming up: deadlines, dates and warnings
7. Your numbers: what moved, when they chose number tools
8. Gaps: what couldn't be read, and anything odd you ignored

Leave out a part that is empty. If the week was quiet, say so; don't pad it. Then ask: **"Did I get this right? Tell me what's wrong, missing or not important."** Apply the corrections and show only what changed. Save them in the settings under `corrections` right away; the build moves them to `learnings.md`.

## 3 Build

Show what will be made (the page list at the top of `wiki.md`), then ask:

**How far back should I go?**
1. 7 days: small start, already read
2. 30 days (suggested): current projects with some history
3. 90 days: the longer story. Takes the most time, and more of it will be out of date

They can go further back later, and stop at any time without losing what is saved.

Then build:

1. Create the wiki folder and starter pages from `wiki.md`. Put the `corrections` in `learnings.md`, then empty them in the settings.
2. **Loading screen.** On a computer with a browser: copy `assets/loading.html` to `<wiki_path>/.ignite/loading.html`, write `progress.js` next to it first, then open the page. Everywhere else, use the text version below.
3. Read one source at a time, newest first. Save its pages before starting the next, so stopping early loses nothing. Update the loading screen when a source starts and when it finishes.
4. Link the pages and fill `index.md`.
5. Write the first `now.md`, then write the last `progress.js` with `"done":true`. Setup itself is not finished until Mornings is answered.

`progress.js` is one line, `window.IGNITE = {…};`, valid JSON between the equals sign and the final semicolon:

```js
window.IGNITE = {"days":30,"sources":{"Calendar":"done","Slack":"reading","Email":"waiting","Meetings":"failed","Documents":"waiting","Tasks":"skipped"},"pages":{"People":6,"Open items":4,"Decisions":2,"Projects":1,"Calls":0,"Where things are":3},"found":{"text":"Launch moves to 12 March","where":"Slack, saved in Decisions"},"storage":"Saved on your computer and in your private Drive folder.","done":false};
```

- If they chose number tools, add one more source, `"Numbers"`, for all of them together. Leave it out otherwise, and the screen won't show it.
- Source states: `waiting`, `reading`, `done`, `failed`, `skipped`. Use the true state. Counts are what is really saved.
- `found` is one real thing just saved, in your own words, under 55 characters. Letters, numbers and simple punctuation only: never paste source text here, and no quotes, backslashes or angle brackets.
- When finished: `"done":true` and `"morning":{"today":["…","…"],"changed":"…","left":"…","start":"…"}`, each under 40 characters. The `storage` line must be true, and names anything that could not be read.
- Delete the whole `.ignite` folder at their next reply after the finished page, and check for it again every time ignite starts. It holds a copy of private information.

Text version, printed again after each source:

```
BUILDING YOUR WIKI                                  last 30 days

  Calendar   done  ✓    ─┐                 ┌─  People            6
  Slack      reading...  │                 ├─  Open items        4
  Email      waiting     ├──►  reads  ─────┼─  Decisions         2
  Meetings   couldn't ✗  │     once        ├─  Projects          1
  Documents  waiting    ─┘                 └─  Calls             0

  Just found:  Launch moves to 12 March
               saved in Decisions, from Slack
```

End with:

```
YOUR WIKI IS READY
  <n> open items · <n> decisions · <n> projects · <n> people · <n> calls

  STORED IN      <folder>  +  <private copy, if any>
  WHO CAN OPEN   <what was checked in storage.md; for this computer only: "anyone who can use this computer account">
  NOT READ       <sources, or "nothing skipped">. Say "fix <source>" any time
```

Then show the first morning page in chat, and offer Obsidian once: "Want to see how it all connects? Install Obsidian (optional), choose 'Open folder as vault' and pick `<wiki_path>`. You can read, search, follow links and see the map. New pages show up there as I write them." The wiki works the same without it.

## 4 Mornings

**When would you like your morning page?**
1. Every weekday at 07:00
2. Another time
3. Only when I ask: type "ignite" and I catch up on whatever is new

Only offer 1 and 2 when `mornings.md` says they are possible here. Otherwise say it is ready whenever they type "ignite", and why. For 1 or 2, follow `mornings.md`.

Set `"setup": "done"`. Close with: "That's it. One word to remember: **ignite**."

Last, offer to add this to `~/CLAUDE.md` so other sessions know the wiki exists. Create the file if missing, never overwrite:

```markdown
## My work wiki (ignite)
My work wiki is at `<wiki_path>`. Read its CLAUDE.md before using it. When something is finished, found out or decided, update the page it belongs to first, with the reason and the source link. Then add one line to `<wiki_path>/wiki/log.md` that links to that page.
```
