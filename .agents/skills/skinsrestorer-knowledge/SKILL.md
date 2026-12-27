---
name: skinsrestorer-knowledge
description: Code map, docs map and known issues for SkinsRestorer. Use when investigating or answering any SkinsRestorer support question.
---

# SkinsRestorer knowledge

SkinsRestorer is a Minecraft server plugin and mod that restores and changes player skins, also on offline-mode servers and behind proxies.

## Known issues

Read `knowledge/known-issues.md` first. Check the "Use when" condition before
reusing a fix. Compare the user's release tag with the source. The `dev`
branch can contain changes that users cannot download yet.

## Code map (`/home/alex/Projects/SkinsRestorer`)

- `api/`: public API for other plugins.
- `shared/`: platform-independent logic (storage, skin lookup, commands, config).
- `bukkit/`, `bungee/`, `velocity/`: platform entry points and adapters.
- `mod/` (`common`, `fabric`, `neoforge`): mod builds.
- `multiver/`: compatibility code for Bukkit versions, ViaVersion and MiniPlaceholders.
- `universal/`: the combined jar that users download.

Verify this map against the code before you rely on it. Update it when it is wrong.

## Docs map

- `content/docs/installation/`: per-platform installation.
- `content/docs/configuration/`: config, database, default skins, restrictions.
- `content/docs/reference/`: exact command syntax, permissions and defaults.
- `content/docs/development/`: Java API and backend integrations.
- `content/docs/troubleshooting/`: common issues, proxy mode, no skin, skin resets, uploads, firewall, incompatibility list, launcher issues, permissions, debugging.
- Start with the English file. When editing a guide, check its existing
  Spanish, Brazilian Portuguese and Russian translations. Use the public
  page URL in replies. Source paths and release hashes belong in the notes.

## Automatic checks

Steward already detects some problems from log text. Read its checks in
`steward/src/bots/steward.rs` to see which problems users get an automatic answer
for.

## Keep this skill current

When a session shows that something here is wrong or missing, propose a change
to this file.
