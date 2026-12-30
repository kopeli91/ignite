# Storage and the private copy

The folder on the computer is the main copy. The online copy is a mirror of the `wiki/` pages and `CLAUDE.md`, never of raw files or attachments.

**Before the first upload, check who can open it, and show the answer.** Private does not always mean only you: a company account can give whole teams access. If anyone else can open it, stop, say who or how many, and ask. If it can't be checked, say that instead of "only you".

## Google Drive

1. Look for a folder called "ignite wiki (private)" owned by them. If there is one, ask before using it. If not, create it at the top of My Drive, not in a shared drive or a shared folder.
2. Read the folder's permissions. Go on only if the owner is the only one, or they say yes to the others. In a company account, mention that the company's administrators may still have access.
3. Upload the pages as plain markdown files, without converting them to Google Docs.
4. Later updates change the existing files. Don't create second copies with the same name. Remove nothing without asking.

## GitHub

1. Needs `git` and `gh`, signed in. Check with `gh auth status`, and show which account it is.
2. Create the repo in their own account, never in an organization unless they ask: `gh repo create <account>/ignite-wiki --private`. If the name is taken, ask.
3. Confirm it is private (`gh repo view <account>/ignite-wiki --json visibility`) and list who has access (`gh api repos/<account>/ignite-wiki/collaborators --jq '.[].login'`).
4. Put `.ignite/` in `.gitignore`. Commit only `CLAUDE.md`, `.gitignore` and `wiki/`. Check the pages for passwords and keys first, and leave those out.
5. Push after each update. Never force push. If the online copy has newer commits, bring them in first.

Work information in a personal account may not be allowed by their employer. Say it once, before the upload.

## This computer only

Nothing is uploaded. A morning page can't be built while the computer is off. They can add an online copy later.
