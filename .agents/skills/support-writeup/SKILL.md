---
name: support-writeup
description: Turn a solved or confirmed SkinsRestorer support case into a docs change, a GitHub issue, or a known-issues entry. Use after a post is solved or a bug is confirmed.
---

# Support writeup

Decide what the case needs. One case can need more than one.

## Known issue

Add an entry to `knowledge/known-issues.md` when the problem can come up again.
Use the format in that file. Include the symptom as users describe it, the exact
log text if any, the cause, the fix, and the source (thread, issue, release).

## Docs change

When the docs are missing, wrong or hard to find for this problem:

1. Find the right page in the docs repository (see `skinsrestorer-knowledge`).
2. Draft the change in `writeups/docs-<topic>.md`: target file, the new or
   changed text, and why.
3. After Alex approves, make the change in the docs repository following its
   `AGENTS.md`.

## GitHub issue

When SkinsRestorer has a bug:

1. Search for an existing issue first. If one exists, draft a comment with the
   new evidence instead.
2. Draft `writeups/issue-<topic>.md` with: title, versions and platform, steps
   to reproduce, expected result, actual result, relevant log lines, and the
   code location you suspect.
3. Remove personal data and server addresses.
4. After Alex approves, create it with `gh issue create -R SkinsRestorer/SkinsRestorer`.

## Steward check

When the problem has a clear, unique log line, suggest an automatic check for
Steward (`steward/src/bots/steward.rs`), so the bot answers it next time.
