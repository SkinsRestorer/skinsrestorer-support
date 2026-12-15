---
name: support-triage
description: Build the queue of open SkinsRestorer support forum posts and channel questions at the start of a support session. Use when asked to go through, check, or triage the support forum.
---

# Support triage

1. List open posts in the support forum (`1058044481246605383`). Skip posts with the
   resolved tag.
2. For each post, read the thread and decide its state:
   - **Waiting on user**: the last message is from staff or Steward and asks
     for something. Skip unless the user has not answered for more than 7 days;
     then suggest closing it.
   - **Needs info**: no logs, no version, or no clear problem. A short request
     for details is enough.
   - **Known issue**: matches `knowledge/known-issues.md` or a troubleshooting
     page.
   - **Needs investigation**: enough evidence, no known answer.
   - **Likely bug**: evidence points at SkinsRestorer code. Needs investigation and
     probably a GitHub issue.
   - **Off-topic or priority support**: not a SkinsRestorer problem, or should go
     to priority support.
3. Read the triage channels listed in `AGENTS.md` (`#support-bot` and `#testers`) back to the last
   session, or 7 days if you do not know when that was. List user questions
   and bug reports that got no answer from staff, and Steward answers that are
   wrong or outdated. Treat each as a queue item with the same states.
4. Show Alex a table, oldest first: post title or channel message link, author, age, state, one-line
   summary, and suggested action.
5. Wait for Alex to pick the order or approve the queue. Then handle posts one at
   a time with `read-logs`, `investigate-issue` and `support-reply`.

Keep the table short. Do not draft replies during triage.
