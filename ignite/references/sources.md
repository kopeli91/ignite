# Reading the sources

Used by the demo, the build and every morning. Read only. Apply `off_limits` before anything is shown or saved.

| # | Source | What to look for | Essential |
|---|---|---|---|
| 1 | Slack or Teams | Questions waiting on them, promises they made, decisions in threads | Yes |
| 2 | Email | Messages from people that need a reply, deadlines, outside contacts | Yes |
| 3 | Calendar | Regular calls, who they meet, what is coming up | Yes |
| 4 | Meeting notes | What was decided, why, and who does what | |
| 5 | Documents | What they worked on most, and the links | |
| 6 | Tasks (Linear, Asana, Jira and so on) | What is theirs, overdue or stuck | |
| 7 | Numbers: Google Ads, Meta Ads, BigQuery, HubSpot, or similar | What moved in the numbers they care about | |

## How to read each one

- **Slack.** Find the person's user ID, then search for their name tag (`<@USERID>`) and for messages from them. The `to:` filter can miss messages. Read whole threads, not single messages: a question is often answered further down. Keep bot messages only when they hold a deadline or a warning.
- **Email.** Drop newsletters, receipts, notifications and sales pitches. Keep threads where a person is waiting for an answer, or a date is set. Check whether they already replied. It is fine to find nothing.
- **Calendar.** Skip declined events. Regular meetings tell you projects and people.
- **Meeting notes.** If the notes tool fails, look for notes sent by email or saved as documents. Skip one-to-ones with a manager or a report when HR is off limits. Record whether you had the full transcript or only a summary.
- **Documents.** Leave out ignite's own wiki folder and its private copy. Prefer what they edited over what they opened.
- **Tasks.** Only tasks they own, and of those the ones that changed in the period, are due in the next 14 days or are past due.
- **Numbers.** Follow the next part. Read only the tools and accounts they chose.

## Numbers (optional)

Only when they chose at least one of these tools. Read the `numbers` settings first: which numbers matter, and where each one lives.

- **Google Ads and Meta Ads.** Per campaign: spend, results and cost per result, plus campaigns that stopped or hit their budget. Use the conversion they named, not every conversion added together. Check that a campaign is really spending: "active" alone doesn't prove it.
- **BigQuery** (or another database). Run only `SELECT` queries, on the tables they named. Queries can cost money: check the size first with a dry run, always filter on dates, and ask before anything over 10 GB. If the size can't be checked, ask first. In a run with nobody present, skip the query and say so under Gaps.
- **HubSpot** (or another CRM). Totals per stage, and deals they own that are stuck or closing soon. Save counts and company names, never contact details or personal notes.

How to compare:

1. Whole days only, in the account's own time zone. Use the last 7 full days against the 7 before, even when the last read was yesterday.
2. Report a change only when it is 20% or more and rests on at least 30 results in one of the two periods. A smaller one can be mentioned if they asked for that number. With fewer results, say "too few to tell".
3. Recent results often arrive late, so the newest days can look worse than they are. If there may be a delay, say so.
4. If two tools disagree, show both with their names. Never mix them into one number, or add up different currencies.
5. **Say what moved, not why, unless a source shows the reason.** Look in the wiki first: a decision, call or launch on that date may explain it, so link it. Otherwise write "reason not known", or mark it "(inferred)".
6. A step to take is a suggestion for them to decide. Never change a budget, bid, campaign, table, deal or contact, even if asked during the morning page: tell them where to do it.
7. Every number carries its period and its source. If there is no web link, name the tool, the account and the dates.

## Sorting

- **Waiting on you:** someone asked, and there is no answer from them yet. Check the latest message before listing it.
- **You promised:** they said they would, and nothing shows it is done.
- **Decision:** the source shows someone deciding. A suggestion is not a decision. Save the reason if it is given; if not, write "reason not stated".
- **Coming up:** a dated deadline or warning, even if nobody asked them about it.
- **A number that moved:** goes under Changed. It goes under Today only if there is something for them to do or decide.
- The newest dated evidence wins. If two sources disagree, say so.
- The same thing in two sources is one item with two links.

## Read once

After each source, write in the wiki's own page `wiki/sources.md` (not this file) how far it was read, with date and time. Use the time you **started** reading that source, taken from the computer's clock (`date`), never an estimate or a time still to come: anything that arrives in between would be missed for good. Next time start there. Move the marker only for a source that was actually read. If a read was cut short by a limit, move it only as far as was read and say so under Gaps.

If a source fails, try twice more, then mark it failed and go on.
