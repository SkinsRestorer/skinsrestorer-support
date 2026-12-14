---
name: investigate-issue
description: Check a theory about a SkinsRestorer support problem against source code, git history, releases, GitHub issues and docs. Use when a post needs more than a known answer.
---

# Investigate an issue

Use the `skinsrestorer-knowledge` skill for where things are.

1. State the theory in one sentence, and what evidence would disprove it.
2. Check `knowledge/known-issues.md` and the troubleshooting docs first.
3. Search the source for the error message, log text, config key or command
   name. Follow the code path from where the error is thrown to what causes it.
4. Check whether it is already fixed:
   - `git -C <repo> log --oneline -S "<text>"` or `--grep "<terms>"`
   - `gh release list -R SkinsRestorer/SkinsRestorer` and the release notes after the
     user's version
5. Search GitHub issues, open and closed:
   `gh issue list -R SkinsRestorer/SkinsRestorer --search "<terms>" --state all`.
6. Decide:
   - **Answered**: cause and fix are confirmed by code, docs or a release.
   - **Probable**: the evidence fits but one fact is unconfirmed. The reply
     asks the user to check that fact.
   - **Bug**: SkinsRestorer behaves wrongly. Draft an issue with `support-writeup`.
   - **Unknown**: say so. Tell Alex what you checked and what you would need.

Report the result with the sources (`file:line`, commit, release, issue or doc
page). Do not present a probable cause as confirmed.
