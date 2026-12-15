---
name: support-reply
description: Write a Discord reply for a SkinsRestorer support forum post. Use when drafting any message that will be posted to Discord.
---

# Support reply

## Content

- Answer the user's actual problem first. One concrete next step is better than
  a list of guesses.
- If information is missing, ask for at most two specific items and say how to
  get them.
- Link the docs page that covers the fix (https://skinsrestorer.net/docs) when one exists.
- If it is a confirmed bug, say so, link or mention the issue, and give a
  workaround if one exists.
- If it is a probable cause, say what to check, not that it is the cause.
- Do not repeat what Steward already posted in the thread.

## Style

- Short. Most replies are 2 to 6 sentences. Hard limit: 2000 characters per
  Discord message.
- Plain, friendly English. Many users are not native speakers or experienced
  server admins. No filler, no apologies, no em dashes.
- Use Discord markdown: `code` for commands, config keys and file names; code
  blocks for config snippets; bullet lists only for steps.
- Wrap links in `<...>` to stop embeds, unless the embed helps.
- Only link to: `skinsrestorer.net`, `github.com/SkinsRestorer`, `modrinth.com`, `hangar.papermc.io`, `papermc.io`, `fabricmc.net`, `neoforged.net`, `spigotmc.org`, `ci.codemc.io`, `minecraft.wiki`, `pastes.dev`, `mclo.gs`, `discord.com`.
- Do not ping staff. Do not promise fixes or release dates.

## Sending

- When you answer a specific message from a user, send it with
  `discord_reply_message` as a reply to that message, with the reply ping on,
  so the user gets a notification and sees what you answer. Usually this is
  the user's latest message in the post.
- Use `discord_reply_to_forum` only when there is no single message to answer,
  for example a general follow-up on a quiet post.

## AI disclosure

End every message with this line, on its own line after a blank line:

```
-# Written by AI and reviewed by a team member.
```

Never leave it out, shorten it, or reword it. It counts toward the
2000-character limit. When you edit a message, keep the line.

## Approval

Show Alex the exact final text before sending it. If Alex edits it, send the
edited text unchanged. After sending, suggest the forum tag to set.
