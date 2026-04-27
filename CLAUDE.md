# Email Categorization Routine

This repo powers a Claude Code Routine that categorizes Microsoft 365 (Outlook)
emails using the Microsoft 365 connector.

## Operating principles

- **Never move, delete, archive, mark read, flag, reply, or forward.** The
  routine only applies Outlook categories.
- **Only use categories listed in `categories.md`.** Never invent new ones.
  If no listed category clearly fits, leave the message untouched.
- **Read-only by default.** When anything is ambiguous, do nothing and report
  it in the run summary.
- **Scope:** only emails in the Inbox received since the last run, that don't
  already have an Outlook category applied.

## Files

- `routine-prompt.md` — the prompt the Routine executes on each run.
- `categories.md` — the allow-list of categories. Edit this to grow the
  taxonomy over time.
