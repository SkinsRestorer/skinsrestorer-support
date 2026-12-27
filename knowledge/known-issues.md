# Known issues

Check the reported version, platform and setup before using a fix. Each entry
points to one guide or release for the next step. The reports below describe
past cases. A matching message alone does not confirm a cause.

Reviewed against SkinsRestorer 15.12.7 on 2026-12-27. If a problem recurs on a
version that includes its fix, record a fresh reproduction and the first error
with private details removed. Keep it open until someone confirms the cause.

## Format

### <Short symptom as users describe it>

- **Log text**: `<exact line, if any>`
- **Affected**: <versions, platforms, setups>
- **Cause**: <one or two sentences>
- **Use when**: <scope or last affected release, first fixed version if known, link>
- **Fix**: <action, how to check it, and any remaining gap>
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

### A hosted server has no `/skin` command even though its owner runs no proxy

- **Log text**: `This plugin is running in PROXY mode!`
- **Affected**: Paper servers on hosts that run their own proxy in front of
  the server, mostly Minefort and Minehut. The user has no BungeeCord or
  Velocity of their own. All versions with `AUTO` detection.
- **Cause**: With `server.proxyMode.detection: AUTO`, SkinsRestorer turns on
  proxy mode when `spigot.yml` has `settings.bungeecord` or the Paper config
  enables Velocity support. The host sets these. In proxy mode the backend only
  registers `/sr status` and `/sr dump`, so `/skin` is missing and nothing is
  stored.
- **Use when**: Host-managed forwarding reports proxy mode on a single server. See [hosted servers](https://skinsrestorer.net/docs/troubleshooting/proxy-mode#hosted-server).
- **Fix**: Check the proxy mode in `/sr dump`. Ask the host whether a proxy
  manages skins. Keep `AUTO` if it does. If the host confirms that the
  server handles skins itself, set `server.proxyMode.detection: DISABLED`
  in `plugins/SkinsRestorer/config.yml`. Restart and try `/skin`. Leave the
  host's forwarding settings alone. The older marker file is deprecated.
- **Source** (seen in 7 threads):
  https://discord.com/channels/186794372468178944/1456748167356874924,
  https://discord.com/channels/186794372468178944/1410628700885483590,
  https://discord.com/channels/186794372468178944/1534527362190803035;
  `shared/src/main/java/net/skinsrestorer/shared/plugin/SRServerPlugin.java:63`
  (`checkProxy`), `bukkit/src/main/java/net/skinsrestorer/bukkit/SRBukkitAdapter.java:160`
  (`determineProxy`).
- **Steward check**: yes, since Steward `efb3d9b`. A text check matches the
  log line and answers conditionally, and the dump analyzer adds a note when
  proxy mode is on.

### `/skin url` fails with a valid image link or says "Expected whitespace to end one argument"

- **Log text**: `Expected whitespace to end one argument, but found trailing data`
- **Affected**: Bukkit, BungeeCord and Velocity before 15.5.3. Fabric and
  NeoForge users should keep the quotes, including in `/sr createcustom`.
- **Cause**: Since 15.5.3 (#1885), Bukkit, BungeeCord and Velocity no longer
  parse commands with Brigadier, so unquoted URLs work there. The mods still
  use Brigadier, which rejects an unquoted URL with this error.
- **Use when**: The platform still parses URL arguments with Brigadier. See [quoted skin URLs](https://skinsrestorer.net/docs/features/skin-upload).
- **Fix**: Use the generated command with the quotes intact, for example
  `/skin url "https://example.com/skin.png" classic`.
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
- **Use when**: The proxy or a backend predates 15.5.2. See [first fixed in 15.5.2](https://github.com/SkinsRestorer/SkinsRestorer/releases/tag/15.5.2).
- **Fix**: Update to 15.5.2 or newer, on the proxy and on every backend.
- **Source** (seen in 4 threads):
  https://discord.com/channels/186794372468178944/1331444363355750531,
  https://discord.com/channels/186794372468178944/1333878744305373247,
  https://discord.com/channels/186794372468178944/1368351410164600862;
  release 15.5.2 notes ("hotfix for `/skin url` ... `for input string`
  error"), issue #1897.
- **Steward check**: partly. The dump analyzer flags an outdated version, but
  nothing matches the error text.

### A cleared skin returns after reconnecting

- **Log text**: The player can see a successful clear while the server log
  records a write error. The exact error depends on the storage backend.
- **Affected**: Confirmed in code for 15.12.7. The first release with the
  storage fix is unknown.
- **Cause**: The command could report success after a failed write. The
  previous selection stayed in storage and could apply again on join.
- **Use when**: The saved selection survives a clear and the log shows a write failure. See [check persistence first](https://skinsrestorer.net/docs/troubleshooting/skin-resets#check-persistence-first).
- **Fix**: Check `/sr info player <uuid>` on the proxy or standalone server
  using the UUID from the server log. Keep the existing record. Resolve the
  storage error, then ask the player to retry the intended change. Compare
  the same record immediately and after reconnecting. If the record stays
  empty, check default skins and launcher overrides. If it returns, compare
  the UUIDs, storage settings and other plugins across servers.
- **Source**: In 15.12.7 see `SkinCommand.java:171-187` and
  `PlayerStorageImpl.java:201-205`. The [storage fix on `dev`](https://github.com/SkinsRestorer/SkinsRestorer/commit/ee293ef2a34cf163b016b48a428c9362b7019b51)
  tests a failed clear followed by a successful retry. A report of a reset
  alone does not establish a write failure.
- **Steward check**: Ask for the first redacted storage error. A version
  warning alone cannot identify the cause.

### Skins are wrong, invisible or reset for players on TLauncher or a similar launcher

- **Log text**: none.
- **Affected**: Mostly offline-mode servers. Players use TLauncher or another
  launcher with its own skin system. Also NPCs (Citizens) look wrong to these
  players.
- **Cause**: The launcher's skin system replaces the skin that the server
  sends. SkinsRestorer cannot detect or change this.
- **Use when**: Only a client with a custom renderer shows the wrong skin. See [launcher checks](https://skinsrestorer.net/docs/troubleshooting/launcher-issues).
- **Fix**: Compare the same player from an unmodified client before
  changing any saved skin. If only the custom launcher shows the problem,
  turn off its skin system and compare again.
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
- **Use when**: A command is missing, intercepted or filtered. See [command conflicts](https://skinsrestorer.net/docs/troubleshooting/incompatibility-list#skin-command).
- **Fix**: Check the command owner and the filter logs. Compare a test server
  with only SkinsRestorer to the same server with the suspected plugin.
  A report about one configuration does not establish a general conflict.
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
- **Use when**: The proxy and its backends disagree about skins. See [proxy setup](https://skinsrestorer.net/docs/troubleshooting/proxy-mode).
- **Fix**: Install SkinsRestorer on the proxy and on every backend, configure
  modern or legacy forwarding, and leave `server.proxyMode.detection: AUTO` on
  the backends.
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
- **Use when**: A Minecraft update triggers a missing mapping warning. See [release history](https://github.com/SkinsRestorer/SkinsRestorer/releases).
- **Fix**: Match the Minecraft version to a released build. The first releases
  for 1.21.3, 1.21.6 and 1.21.8 are listed above. For 26.3 use 15.12.6 and
  for 26.4 use 15.12.7. If support is pending, keep the last working pair
  and collect the exact server build. A change on `dev` can still be unreleased.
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
- **Cause**: In the June 2025 cases, the name lookup and its backups failed.
  A single failed request has several possible causes.
- **Use when**: Multiple known names fail during the same time window. See [lookup checks](https://skinsrestorer.net/docs/troubleshooting/firewall#narrow-down-the-service).
- **Fix**: Run `/sr status` and compare two known names. If only one fails,
  check its spelling. If many fail, record which checks fail and when.
  The service changes on June 11 and 12 addressed that incident only.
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
- **Use when**: The proxy runs SkinsRestorer. See [where to set permissions](https://skinsrestorer.net/docs/troubleshooting/permissions).
- **Fix**: Set SkinsRestorer permissions on the proxy (for example LuckPerms
  on Velocity or BungeeCord). Run skin commands from the proxy console, or
  forward them to the proxy.
- **Source** (seen in 3 threads):
  https://discord.com/channels/186794372468178944/1408048924454813807,
  https://discord.com/channels/186794372468178944/1395365897186840679,
  https://discord.com/channels/186794372468178944/1290530963134353418.
- **Steward check**: no.

### An automatic update broke something, or the user wants to keep a version

- **Log text**: none.
- **Affected**: Bukkit-based servers, where SkinsRestorer downloads updates
  automatically. Seen with placeholders after 15.4.4 and with the Akropolis
  lobby plugin after 15.6.0. The first fixed builds are unconfirmed.
- **Cause**: The auto-updater installed a newer release with a regression.
- **Use when**: An automatic download preceded a regression. See [manual updates](https://skinsrestorer.net/docs/configuration/auto-update).
- **Fix**: Record the last working and first failing builds. To pause automatic
  downloads, create an empty `plugins/SkinsRestorer/noautoupdate.txt` and
  restart. Check the release notes and retest on a separate server before
  resuming automatic downloads.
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
- **Use when**: A backend integration needs the API in proxy mode. See [backend API setup](https://skinsrestorer.net/docs/development/proxy-api).
- **Fix**: Enable the backend API and shared database only where needed.
  Use `provided` or `compileOnly`. On Bukkit, declare `depend: [SkinsRestorer]`
  if the integration is required. Use `softdepend` for an optional integration
  and check that SkinsRestorer is enabled before loading it. Version 15.6.4
  changed the error message. It did not configure the database.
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
- **Use when**: A standard Java client receives a high-resolution texture. See [skin sizes](https://skinsrestorer.net/docs/features/skin-design).
- **Fix**: Use a 64×64 skin and test it with an unmodified Java client.
- **Source** (seen in 2 threads):
  https://discord.com/channels/186794372468178944/1408008027180630098,
  https://discord.com/channels/186794372468178944/1393725320921874463.
- **Steward check**: no.

### Console shows "Error getting Eclipse UUID" or a 403 from a backup API

- **Log text**: `[SkinsRestorer] Error getting Eclipse UUID`
- **Affected**: Any platform, with debug logging or during `/sr status`.
- **Cause**: The service check tests each lookup API separately. One failing
  backup API does not stop skin lookups.
- **Use when**: A backup service fails but actual lookups work. See [service checks](https://skinsrestorer.net/docs/troubleshooting/common-issues#does-a-green-status-mean-all-services-work).
- **Fix**: Check a skin change. If it succeeds, one failed backup check
  needs no server change. If actual lookups fail too, collect the affected
  checks, UTC time and server version before assuming another outage.
- **Source** (seen in 2 threads):
  https://discord.com/channels/186794372468178944/1274760273772675122,
  https://discord.com/channels/186794372468178944/1457001541553881211;
  `shared/src/main/java/net/skinsrestorer/shared/connections/ServiceCheckerService.java:80`
  (logged at debug level).
- **Steward check**: no.

### Data does not move when switching from file storage to MySQL

- **Log text**: none.
- **Affected**: Servers that change `database` from file storage to MySQL or
  PostgreSQL.
- **Cause**: SkinsRestorer has no migration between storage types.
- **Use when**: The server switched storage types. See [before switching](https://skinsrestorer.net/docs/configuration/database#before-you-switch).
- **Fix**: Back up both stores and keep the original files. To recover a
  single custom skin, use the original image with `/sr createcustom`.
  This does not migrate selections or account history. Follow
  [issue #848](https://github.com/SkinsRestorer/SkinsRestorer/issues/848)
  for storage migration. No first fixed release is known.
- **Source** (seen in 1 thread, and 2 related questions):
  https://discord.com/channels/186794372468178944/1345382159355084830,
  https://discord.com/channels/186794372468178944/1377710027535679508;
  issue #848 (open).
- **Steward check**: no.

### Custom capes cannot be set

- **Log text**: none.
- **Cause**: Custom image files cannot become signed capes. An equipped
  player cape and the capes available to Skin Studio are separate choices.
- **Use when**: A user wants to upload a custom cape image. See [cape limits](https://skinsrestorer.net/docs/features/capes).
- **Fix**: Use an equipped cape or a cape offered by the selected upload
  method. If access changes, refresh the list or generate the skin without
  a cape. An arbitrary cape image remains unsupported.
- **Source** (seen in 1 thread):
  https://discord.com/channels/186794372468178944/1380497831957106698.
- **Steward check**: no.

### Players get "You do not have permission to use this skin"

- **Log text**: `You do not have permission to use this skin.`
- **Cause**: `commands.perSkinPermissions` is `true` and
  `commands.perSkinPermissionsConsent` is set to `"I will follow the rules"`,
  so each skin needs its own permission. Without the consent value, the check
  stays off.
- **Use when**: Per-skin permissions and consent are both enabled. See [permission rules](https://skinsrestorer.net/docs/configuration/restrict-skins#require-permission-for-each-skin).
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
- **Use when**: An operator wants custom help or syntax text. See [command settings](https://skinsrestorer.net/docs/reference/commands).
- **Fix**: Turn on `commands.customHelp.enabled` and write the help text in
  `commands.customHelp.message`. Translation of the framework messages is
  tracked in [issue #1880](https://github.com/SkinsRestorer/SkinsRestorer/issues/1880).
- **Source** (seen in 1 thread, and 1 without a fix):
  https://discord.com/channels/186794372468178944/1436896196148068418;
  `shared/src/main/java/net/skinsrestorer/shared/config/CommandConfig.java:106`.
- **Steward check**: no.

### Skins reset or look broken on a hybrid server (Mohist, Arclight)

- **Log text**: none.
- **Affected**: Forge or NeoForge servers with a Bukkit layer.
- **Cause**: Hybrid servers change profile APIs and refresh behavior.
- **Use when**: Only a hybrid server shows the problem. See [hybrid servers](https://skinsrestorer.net/docs/troubleshooting/incompatibility-list#forks-and-hybrid-servers).
- **Fix**: Reproduce on Paper or a matching Fabric or NeoForge mod build.
- **Source** (seen in 1 thread):
  https://discord.com/channels/186794372468178944/1380257723106721883.
- **Steward check**: partly. The dump analyzer flags only hybrid proxies, not
  hybrid servers. Staff can post `/forge` manually.

### The Fabric or NeoForge mod does not load on an older Minecraft version

- **Log text**: none. The loader rejects the mod.
- **Cause**: Each mod release targets one Minecraft version. The newest
  release does not support older modpack versions.
- **Use when**: The loader rejects a mod after a version change. See [mod versions](https://skinsrestorer.net/docs/installation/requirements#fabric-and-neoforge-15126).
- **Fix**: For Minecraft 26.3, use SkinsRestorer 15.12.6. For 26.4, use
  15.12.7. Choose the JAR named for Fabric or NeoForge and check the loader
  version. The plugin JAR belongs in `plugins` on plugin servers.
- **Source** (seen in 1 thread):
  https://discord.com/channels/186794372468178944/1458150609155788820.
- **Steward check**: no.
