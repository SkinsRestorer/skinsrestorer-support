---
name: read-logs
description: Extract the setup and the real error from SkinsRestorer logs, dumps, pastes and screenshots in a support post. Use before investigating or answering a post that has logs.
---

# Read logs

## What users send

- **`/sr dump`**: a link with SkinsRestorer version, platform, server software, proxy mode and config. Ask for it first if the post has none. Steward analyzes dumps automatically; its analyzer is in `steward/src/bots/steward/dump.rs`.
- **Server logs** (`logs/latest.log`): from the backend server, the proxy, or both. In proxy setups, you usually need both.
- **Screenshots**: often of a client error or a console snippet.

## How to read them

1. Find the setup: server software and version, proxy (BungeeCord, Velocity) or not, online or offline mode, SkinsRestorer version and where it is installed (proxy, backend, or both).
2. Compare the SkinsRestorer version with the latest release (`gh release view -R SkinsRestorer/SkinsRestorer`). An outdated version is the first thing to fix.
3. Find the first `[SkinsRestorer]` error or warning after startup, and the first stack trace that has `net.skinsrestorer` in it. Later errors are often follow-up failures.
4. Check plugin and mod lists against `content/docs/troubleshooting/incompatibility-list.mdx`.
5. For skin lookup or upload errors, check whether the cause is Mojang or MineSkin rate limits or network access (see `firewall.mdx`), and not SkinsRestorer itself.
6. Note what is missing. If the evidence is not enough, the reply asks for the one or two items that would decide the case.

## Output

Write a short summary for the thread:

- Setup (versions, platform, mode)
- The first relevant error, quoted with its source line
- Other suspicious lines
- What is missing
