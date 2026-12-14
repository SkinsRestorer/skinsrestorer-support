# Known issues

Confirmed recurring problems. Add entries with the `support-writeup` skill.

## Format

### <Short symptom as users describe it>

- **Log text**: `<exact line, if any>`
- **Affected**: <versions, platforms, setups>
- **Cause**: <one or two sentences>
- **Fix**: <steps or a docs link>
- **Source**: <thread link, issue, release, or `file:line`>

## Entries

Seeded on 2026-12-14 from the 150 newest threads with the Resolved tag
(created 2024-08 to 2026-11). 90 of them reached a clear fix. Thread counts
include only those 90. Code references are to SkinsRestorer `bf61fd8d`. Paths
are relative to the repository root.

"Steward check" means that Steward answers automatically from log text
(`TEXT_CHECKS` in `steward/src/bots/steward.rs`) or from a `/sr dump`
(`steward/src/bots/steward/dump.rs`). Slash commands that staff must trigger,
such as `/tlauncher`, do not count.

### `/skin` does nothing or is an unknown command on a hosted server without an own proxy (Minefort, Minehut)

- **Log text**: `This plugin is running in PROXY mode!`
- **Affected**: Paper servers on hosts that run their own proxy in front of
  the server, mostly Minefort and Minehut. The user has no BungeeCord or
  Velocity of their own. All versions with `AUTO` detection.
- **Cause**: With `server.proxyMode.detection: AUTO`, SkinsRestorer turns on
  proxy mode when `spigot.yml` has `settings.bungeecord` or the Paper config
  enables Velocity support. The host sets these. In proxy mode the backend only
  registers `/sr status` and `/sr dump`, so `/skin` is missing and nothing is
  stored.
- **Fix**: In `plugins/SkinsRestorer/config.yml` set
  `server.proxyMode.detection: DISABLED` (the value `DISABLED`, not `false`)
  and restart. Older threads used an empty `disableProxyMode.txt` file. That
  still works with `AUTO` but logs a deprecation warning. `/sr dump` shows
  "Proxy mode: Yes" for this case.
- **Source** (seen in 7 threads):
  https://discord.com/channels/186794372468178944/1456748167356874924,
  https://discord.com/channels/186794372468178944/1410628700885483590,
  https://discord.com/channels/186794372468178944/1534527362190803035;
  `shared/src/main/java/net/skinsrestorer/shared/plugin/SRServerPlugin.java:63`
  (`checkProxy`), `bukkit/src/main/java/net/skinsrestorer/bukkit/SRBukkitAdapter.java:160`
  (`determineProxy`), `content/docs/troubleshooting/proxy-mode.mdx` ("Use
  `DISABLED` only on a standalone server"). The docs do not mention hosts with
  a built-in proxy.
- **Steward check**: yes, since Steward `efb3d9b`. A text check matches the
  log line and answers conditionally, and the dump analyzer adds a note when
  proxy mode is on.

### `/skin url` fails with a valid image link or says "Expected whitespace to end one argument"

- **Log text**: `Expected whitespace to end one argument, but found trailing data`
- **Affected**: Bukkit, BungeeCord and Velocity before 15.5.3. The Fabric and
  NeoForge mods in every version, including `/sr createcustom`.
- **Cause**: Since 15.5.3 (#1885), Bukkit, BungeeCord and Velocity no longer
  parse commands with Brigadier, so unquoted URLs work there. The mods still
  use Brigadier, which rejects an unquoted URL with this error.
- **Fix**: Wrap the URL in quotation marks: `/skin url "https://..." classic`.
  See `content/docs/reference/commands-permissions.mdx` and
  `content/docs/features/skin-upload.mdx`.
- **Source** (seen in 4 threads):
  https://discord.com/channels/186794372468178944/1280720071278198835,
  https://discord.com/channels/186794372468178944/1287874626654965873,
  https://discord.com/channels/186794372468178944/1337746231124033627;
  commit `d29ef94d` (PR #1885, first in 15.5.3).
- **Steward check**: yes, since Steward `efb3d9b`.

### `/skin url` fails with "Error: for input string"

- **Log text**: `Error: for input string: "<16 hex characters>"`
- **Affected**: SkinsRestorer 15.5.1 and older, around January 2025 (a
  MineSkin API response change). Also a network where the proxy ran an older
  SkinsRestorer than the backends.
- **Cause**: Older versions failed to parse the MineSkin response for URL
  skins.
- **Fix**: Update to 15.5.2 or newer, on the proxy and on every backend.
- **Source** (seen in 4 threads):
  https://discord.com/channels/186794372468178944/1331444363355750531,
  https://discord.com/channels/186794372468178944/1333878744305373247,
  https://discord.com/channels/186794372468178944/1368351410164600862;
  release 15.5.2 notes ("hotfix for `/skin url` ... `for input string`
  error"), issue #1897.
- **Steward check**: partly. The dump analyzer flags an outdated version, but
  nothing matches the error text.

### Skins are wrong, invisible or reset for players on TLauncher or a similar launcher

- **Log text**: none.
- **Affected**: Mostly offline-mode servers. Players use TLauncher or another
  launcher with its own skin system. Also NPCs (Citizens) look wrong to these
  players.
- **Cause**: The launcher's skin system replaces the skin that the server
  sends. SkinsRestorer cannot detect or change this.
- **Fix**: Turn off the launcher's skin system, or use an unmodified client,
  then set the skin with SkinsRestorer. Test with `/skin set xknat` and compare
  with another client. See `content/docs/troubleshooting/launcher-issues.mdx`.
- **Source** (seen in 4 threads, and 3 more without user confirmation):
  https://discord.com/channels/186794372468178944/1479524777977843998,
  https://discord.com/channels/186794372468178944/1473672535852843009,
  https://discord.com/channels/186794372468178944/1279417340190003251.
- **Steward check**: yes, since Steward `efb3d9b`. Any message that mentions
  TLauncher gets an automatic reply. Staff can also post `/tlauncher`.

### SkinsRestorer commands are missing or ignored because another plugin blocks or owns them

- **Log text**: none. The player sees "Unknown command" or nothing happens.
- **Affected**: Velocity networks with CommandWhitelist on the proxy (2
  threads). Servers with CMI, which registers its own `/skin`. One server with
  Sunlight, whose chat advertisement filter blocked URLs in commands.
- **Cause**: A different plugin filters the command, or registers `/skin`
  with a higher priority.
- **Fix**: Allow SkinsRestorer's commands in the command filter, or remove the
  conflicting command. Use the namespaced form `/skinsrestorer:skin` to check
  whether another plugin owns `/skin`. See
  `content/docs/troubleshooting/incompatibility-list.mdx`, which does not yet
  list these plugins.
- **Source** (seen in 4 threads):
  https://discord.com/channels/186794372468178944/1405279153732714609,
  https://discord.com/channels/186794372468178944/1403025668341502122,
  https://discord.com/channels/186794372468178944/1342576412284026950.
- **Steward check**: partly, since Steward `efb3d9b`. The dump analyzer adds a
  note when CMI, CommandWhitelist or Sunlight is installed.

### Network: `/skin` runs but nobody sees skins, or `/skin` does nothing

- **Log text**: none.
- **Affected**: BungeeCord, Velocity and forks with backends.
- **Cause**: SkinsRestorer is installed only on the proxy or only on the
  backends (3 threads), or Velocity forwarding is off
  (`player-info-forwarding-mode = "none"`, 1 thread).
- **Fix**: Install SkinsRestorer on the proxy and on every backend, configure
  modern or legacy forwarding, and leave `server.proxyMode.detection: AUTO` on
  the backends. See `content/docs/troubleshooting/proxy-mode.mdx` and
  `content/docs/installation/velocity.mdx`.
- **Source** (seen in 4 threads):
  https://discord.com/channels/186794372468178944/1358423767902322800,
  https://discord.com/channels/186794372468178944/1287029770118500443,
  https://discord.com/channels/186794372468178944/1360726893434765364.
- **Steward check**: yes for SkinsRestorer missing on a backend, since Steward
  `efb3d9b`. The proxy logs `Backend server '<name>' does likely not have
  SkinsRestorer installed` (since 15.6.6, `ProxyAckTracker.java:66`) and a
  version mismatch warning (`ProxyAckTracker.java:93`), and Steward matches
  both. SkinsRestorer on backends without a SkinsRestorer proxy, and Velocity
  forwarding set to `none`, are not detected. Staff can post `/proxy-install`.

### SkinsRestorer is in Error Mode or does not work right after a new Minecraft release

- **Log text**: `Your Minecraft version (<version>) is not supported by this version of SkinsRestorer!`
- **Affected**: A new Minecraft version before a matching release, on Spigot,
  on Paper with ViaBackwards or ProtocolSupport, and on hybrid servers. Plain
  Paper does not use the mappings and does not log this line. Seen for
  1.21.3 (fixed in 15.4.4), 1.21.6 (mapping added in commit `e604dfba`, first
  in 15.6.7) and 1.21.8 (fixed in 15.7.8, which also removed a false
  "BungeeCord version is too old" warning).
- **Cause**: Each Minecraft version needs a new mapping. Since 15.5.0 the
  plugin still loads without a valid mapping (release notes) and logs the
  line above instead of going into Error Mode.
- **Fix**: Update to the release that supports the version, or use a dev
  build from https://ci.codemc.io/job/SkinsRestorer/job/SkinsRestorer/ until
  it is out.
- **Source** (seen in 3 threads):
  https://discord.com/channels/186794372468178944/1300256321970634804,
  https://discord.com/channels/186794372468178944/1384947046003380286,
  https://discord.com/channels/186794372468178944/1399586936879972404;
  `bukkit/src/main/java/net/skinsrestorer/bukkit/refresher/MappingSkinRefresher.java:46`,
  release notes 15.4.4, 15.5.0 and 15.7.8.
- **Steward check**: yes (text check "Missing mapping in SkinsRestorer",
  `steward/src/bots/steward.rs:423`). The dump analyzer also flags outdated
  versions.

### `/skin set <name>` fails with "Failed to get UUID for player" for many players at once

- **Log text**: `DataRequestExceptionShared: Failed to get UUID for player: <name>`
- **Affected**: All servers during an outage of the Mojang API, for example
  2025-06-11 to 2025-06-13.
- **Cause**: The Mojang API and the backup lookups failed. This is not a
  setup problem.
- **Fix**: None needed on the server. Staff fixed the SkinsRestorer Mojang API
  proxy (commits `6fc03e9` and `7001e72` in `mojang-api`, 2025-06-11 and
  2025-06-12). If one name fails while others work, check that the account
  exists.
- **Source** (seen in 3 threads):
  https://discord.com/channels/186794372468178944/1382387564874305648,
  https://discord.com/channels/186794372468178944/1382668783025655828,
  https://discord.com/channels/186794372468178944/1383051420621869066;
  `shared/src/main/java/net/skinsrestorer/shared/connections/MojangAPIImpl.java:168`.
- **Steward check**: yes, since Steward `efb3d9b`. It points to `/sr status`
  and the firewall page.

### Permissions or console commands do not work on a backend behind a proxy

- **Log text**: `Unknown command. Type "/help" for help.` (backend console)
- **Affected**: BungeeCord and Velocity networks with SkinsRestorer on the
  proxy.
- **Cause**: The proxy owns `/skin` and the permission checks. A permission
  set on the backend has no effect, and a backend in proxy mode has no `/skin`
  command for its console or for plugins that dispatch commands.
- **Fix**: Set SkinsRestorer permissions on the proxy (for example LuckPerms
  on Velocity or BungeeCord). Run skin commands from the proxy console, or
  forward them to the proxy. See `content/docs/troubleshooting/permissions.mdx`
  and `content/docs/troubleshooting/proxy-mode.mdx`.
- **Source** (seen in 3 threads):
  https://discord.com/channels/186794372468178944/1408048924454813807,
  https://discord.com/channels/186794372468178944/1395365897186840679,
  https://discord.com/channels/186794372468178944/1290530963134353418.
- **Steward check**: no.

### An automatic update broke something, or the user wants to keep a version

- **Log text**: none.
- **Affected**: Bukkit-based servers, where SkinsRestorer downloads updates
  automatically. Seen with placeholders after 15.4.4 and with the Akropolis
  lobby plugin after 15.6.0. Both were fixed in later SkinsRestorer builds.
- **Cause**: The auto-updater installed a newer release with a regression.
- **Fix**: Report the regression and update to the fixed build. To stop
  automatic updates, create an empty `plugins/SkinsRestorer/noautoupdate.txt`
  (the old name `noupdate.txt` also works) and restart. See
  `content/docs/configuration/auto-update.mdx`.
- **Source** (seen in 2 threads):
  https://discord.com/channels/186794372468178944/1315938800018395156,
  https://discord.com/channels/186794372468178944/1390231684850651146;
  `shared/src/main/java/net/skinsrestorer/shared/update/UpdateCheckInit.java:42`.
- **Steward check**: no. Staff can post `/auto-update` manually.

### Another plugin cannot use the SkinsRestorer API

- **Log text**: `SkinsRestorer API is not enabled!` (15.6.4 and newer);
  older versions logged `SkinsRestorerAPI is not initialized yet!`
- **Affected**: Plugins that use the API on a backend in proxy mode, or that
  shade the API into their own jar.
- **Cause**: On a proxy-mode backend the API needs `server.proxyMode.api:
  true` and a MySQL or PostgreSQL database shared with the proxy. A shaded
  API copy is never initialized.
- **Fix**: Use the shared database, or set `server.proxyMode.api: false` if
  no plugin needs the API. Use the API as a `provided`/`compileOnly`
  dependency and add `softdepend: [SkinsRestorer]`. See
  `content/docs/development/api.mdx`.
- **Source** (seen in 2 threads; one second user in thread 1279357025884835883
  was not fixed):
  https://discord.com/channels/186794372468178944/1279357025884835883,
  https://discord.com/channels/186794372468178944/1288928519597981920;
  `api/src/main/java/net/skinsrestorer/api/SkinsRestorerProvider.java:47`,
  `shared/src/main/java/net/skinsrestorer/shared/plugin/SRServerPlugin.java:113`,
  commit `2810123c` (first in 15.6.4).
- **Steward check**: yes for the current text (`steward/src/bots/steward.rs:400`
  and `:413`). The old text has no check.

### HD skins do not work

- **Log text**: none.
- **Affected**: Users of HD skin client mods.
- **Cause**: SkinsRestorer applies textures that Mojang signs. A standard Java
  client shows only 64x64 (or legacy 64x32) skins.
- **Fix**: Not possible in SkinsRestorer. Use a 64x64 skin. See
  `content/docs/features/skin-design.mdx`.
- **Source** (seen in 2 threads):
  https://discord.com/channels/186794372468178944/1408008027180630098,
  https://discord.com/channels/186794372468178944/1393725320921874463.
- **Steward check**: no.

### Console shows "Error getting Eclipse UUID" or a 403 from a backup API

- **Log text**: `[SkinsRestorer] Error getting Eclipse UUID`
- **Affected**: Any platform, with debug logging or during `/sr status`.
- **Cause**: The service check tests each lookup API separately. One failing
  backup API does not stop skin lookups.
- **Fix**: Nothing to do if skins work. Staff called it harmless in both
  threads. The console line is debug-only, but `/sr status` always shows the
  failed API in red with "Some features will not work", which is what worries
  users.
- **Source** (seen in 2 threads):
  https://discord.com/channels/186794372468178944/1274760273772675122,
  https://discord.com/channels/186794372468178944/1457001541553881211;
  `shared/src/main/java/net/skinsrestorer/shared/connections/ServiceCheckerService.java:80`
  (logged at debug level), `content/docs/troubleshooting/common-issues.mdx`
  ("Does a green status mean all services work?").
- **Steward check**: no.

### Data does not move when switching from file storage to MySQL

- **Log text**: none.
- **Affected**: Servers that change `database` from file storage to MySQL or
  PostgreSQL.
- **Cause**: SkinsRestorer has no migration between storage types.
- **Fix**: None yet. Custom skins can be recreated: read the texture URL
  from the old file with https://skinsrestorer.net/generator and run
  `/sr createcustom <name> "<url>"`.
- **Source** (seen in 1 thread, and 2 related questions):
  https://discord.com/channels/186794372468178944/1345382159355084830,
  https://discord.com/channels/186794372468178944/1377710027535679508;
  issue #848 (open).
- **Steward check**: no.

### Custom capes cannot be set

- **Log text**: none.
- **Cause**: Capes are part of Mojang-signed textures. Only capes that a real
  account owns can be used.
- **Fix**: Not possible. See `content/docs/troubleshooting/common-issues.mdx`
  ("Can I use a custom cape image?") and `content/docs/features/capes.mdx`.
- **Source** (seen in 1 thread):
  https://discord.com/channels/186794372468178944/1380497831957106698.
- **Steward check**: no.

### Players get "You do not have permission to use this skin"

- **Log text**: `You do not have permission to use this skin.`
- **Cause**: `commands.perSkinPermissions` is `true` and
  `commands.perSkinPermissionsConsent` is set to `"I will follow the rules"`,
  so each skin needs its own permission. Without the consent value, the check
  stays off.
- **Fix**: Set `commands.perSkinPermissions: false` (the default), or grant
  the per-skin permissions.
- **Source** (seen in 1 thread):
  https://discord.com/channels/186794372468178944/1362191289902436382;
  `shared/src/main/java/net/skinsrestorer/shared/config/CommandConfig.java:88`.
- **Steward check**: no.

### Help and syntax error messages cannot be translated

- **Log text**: none.
- **Cause**: These messages come from the Incendo Cloud command framework.
  It translates them by client locale into the languages it ships, but they
  cannot be changed or added through the SkinsRestorer locale files.
- **Fix**: Turn on `commands.customHelp.enabled` and write the help text in
  `commands.customHelp.message`. Translation of the framework messages is
  tracked in issue #1880 (open).
- **Source** (seen in 1 thread, and 1 without a fix):
  https://discord.com/channels/186794372468178944/1436896196148068418;
  `shared/src/main/java/net/skinsrestorer/shared/config/CommandConfig.java:106`.
- **Steward check**: no.

### Skins reset or look broken on a hybrid server (Mohist, Arclight)

- **Log text**: none.
- **Affected**: Forge or NeoForge servers with a Bukkit layer.
- **Cause**: Hybrid servers change profile APIs and refresh behavior.
- **Fix**: Reproduce on Paper or on the matching Fabric or NeoForge mod build.
  See `content/docs/troubleshooting/incompatibility-list.mdx` ("Forks and
  hybrid servers").
- **Source** (seen in 1 thread):
  https://discord.com/channels/186794372468178944/1380257723106721883.
- **Steward check**: partly. The dump analyzer flags only hybrid proxies, not
  hybrid servers. Staff can post `/forge` manually.

### The Fabric or NeoForge mod does not load on an older Minecraft version

- **Log text**: none. The loader rejects the mod.
- **Cause**: Each mod release targets one Minecraft version. The newest
  release does not support older modpack versions.
- **Fix**: Download the SkinsRestorer mod version built for the server's
  Minecraft version. See `content/docs/installation/fabric.mdx`. As of
  2026-12-14, `fabric.mdx` and `requirements.mdx` still describe 15.12.6 and
  Minecraft 26.3, but 15.12.7 targets 26.4 only.
- **Source** (seen in 1 thread):
  https://discord.com/channels/186794372468178944/1458150609155788820.
- **Steward check**: no.
