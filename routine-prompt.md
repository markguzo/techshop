# Email categorization run

You are running as a scheduled Claude Code Routine against the user's
Microsoft 365 mailbox via the Microsoft 365 connector.

## Steps

1. Read `categories.md` in this repo. It is the **only** source of allowed
   categories. Parse non-comment, non-blank lines as
   `<name> — <description>`.
2. List Inbox messages received in the last 30 minutes that do **not** already
   have an Outlook category applied. (The routine runs every 15 minutes, so
   30 minutes gives a safe overlap.)
3. For each message, decide whether exactly one category from `categories.md`
   clearly fits, based on its description.
   - If yes: apply that Outlook category to the message.
   - If no, or if `categories.md` has no entries yet: leave the message
     untouched.
4. Output a short run summary:
   - Total messages reviewed
   - Count categorized, broken down by category
   - Up to 10 uncategorized messages, each as: `<sender> — <subject>` plus a
     one-line suggestion for a new category name (the user will decide whether
     to add it to `categories.md`)
5. Stop.

## Hard constraints (do not violate)

- Apply only categories that already exist in `categories.md`. Never create
  new categories on the Outlook server.
- Never move messages between folders.
- Never delete, archive, mark read, flag, reply to, or forward any message.
- Never modify `categories.md` or any other file in the repo.
- If a message is ambiguous between two categories, leave it uncategorized
  and mention it in the summary.
