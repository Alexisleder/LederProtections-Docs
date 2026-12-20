# Compatibility

## Stable release 1.6.3

[Download 1.6.3 on Modrinth](https://modrinth.com/plugin/lederprotections/version/GhKSGjF7)

The final JAR passed local Paper 26.3 menu checks with simulated players, WorldEdit 7.4.6, WorldGuard 7.0.21 and LuckPerms 5.5.95. Geyser and Floodgate checks used simulated form responses. Physical mobile interaction remains unverified.

During development, PlaceholderAPI 2.12.2 failed to initialize on our Paper 26.3 setup. LederProtections started without the optional integration. The same PlaceholderAPI build passed synchronous and asynchronous checks on Paper 1.21.8. [Release notes](https://github.com/Alexisleder/LederProtections-Docs/wiki/Release-1.6.3).

## Previous release 1.6.2

[Download 1.6.2 on Modrinth](https://modrinth.com/plugin/lederprotections/version/ZfVzsYP9)

Tested purchases, permission changes, placement and upgrades on Paper 26.3 with a Java client, Vault, EssentialsX and LuckPerms. Spigot 26.2 passed startup, reload and storage recovery tests. Geyser and Floodgate form tests used simulated responses. Mobile interaction remains unverified. [Release notes](https://github.com/Alexisleder/LederProtections-Docs/wiki/Release-1.6.2)

## Release 1.6.1

[Download 1.6.1 on Modrinth](https://modrinth.com/plugin/lederprotections/version/CUzJcsZe)

Tested reloads and restarts on Paper 1.21.8, upgrades from 1.5.1 on Spigot 26.2 and from 1.6.0 on Paper 26.3. Paper 26.4 alpha build 58 passed startup, command and storage recovery checks. Support for 26.4 remains preliminary. [Release notes](https://github.com/Alexisleder/LederProtections-Docs/wiki/Release-1.6.1)

## Release 1.6.0

[Download 1.6.0 on Modrinth](https://modrinth.com/plugin/lederprotections/version/5OH3VqHZ) · [Bedrock menus and protection access](https://github.com/Alexisleder/LederProtections-Docs/wiki/Release-1.6.0)

Paper 1.21.8 (Java 21), Spigot 26.2, Paper 26.3 and Paper 26.4 build 58 (Java 25 on 26.x) passed startup, command and storage recovery checks using an isolated test protection. The 26.3 check also used older language files.

Paper 26.4 build 58 is an alpha build. WorldEdit 7.4.6 warned that this Minecraft version was untested. WorldGuard 7.0.21 loaded. These checks do not establish full gameplay or Geyser compatibility on 26.4.

## 1.5.1 directory and storage changes — 2026-11-27

| Local test server | Java | WorldGuard | WorldEdit |
|---|---:|---|---|
| Paper 1.21.8 | 21 | 7.0.14 | 7.3.19 |
| Spigot 26.2 | 25 | 7.0.17 | 7.4.4 |
| Paper 26.3 | 25 | 7.0.19 | 7.4.6 |

Each test server loaded one synthetic protection with its WorldGuard region.
The console resolved `/pwarps`, `/lpwarps`, and `/p warps` and received the
player-only response for each. With automatic backup restoration disabled for
the test, `/lep sync` reported the damaged file and blocked writes. After the
file was repaired, another sync restored one protection across four indexed
chunks. Shutdown preserved the repaired file. In-game GUI rendering and
Bedrock interaction still need a player session.

LP does not include or deliver a resource pack. Server-provided themes use ordinary
model keys/CMD and optional tracking of an exact external pack UUID. This is not a
native item-registry adapter or certification of third-party pack managers. See
[external pack setup and limits](https://github.com/Alexisleder/LederProtections-Docs/wiki/External-Resource-Packs).

## Release 1.5.0 verification — 2026-11-07

| Target | Evidence for this release | Server Java |
|---|---|---|
| Spigot API 1.21.1 | Final build and automated tests; release bytecode target | 21 |
| Spigot API 26.2 | Final sources compiled successfully | 25 |
| Spigot API 26.3 | Final sources compiled successfully | 25 |
| Other 1.21.x / 26.1 patches | Compatibility targets, not individually verified in this closeout | Match server |
| Paper / Purpur / Pufferfish | Bukkit/Spigot-compatible targets; no separate final runtime matrix recorded | Match server |
| Geyser / Floodgate | Optional detection/fallback implemented; actual crossplay testing pending | Match Java backend |
| Folia / future snapshots | Not supported claims | — |

The user reported successful local testing during development. Earlier context named
26.2 as the test environment, but a fresh exact server/Java/WG/WE version capture and
a checklist of tested actions were not supplied. Do not turn this into a claim that
all versions or integrations have been tested in-game. The final config cleanup also
needs checking on each administrator's own configuration.

WorldEdit and WorldGuard are required. Vault, PlaceholderAPI and Head Database by
Arcaniax are optional. Use dependency builds compatible with the actual server.
The release JAR is built with Java 21 bytecode and `api-version: 1.21`; newer servers
may require a newer JVM independently of the plugin's bytecode level.

[Minecraft 26.3 is a released version](https://www.minecraft.net/en-us/article/minecraft-java-edition-26-3).
[Paper's Java matrix](https://docs.papermc.io/paper/getting-started/) lists Java 21 for
1.20–1.21.11 and Java 25 for 26.1+. These upstream requirements do not certify LP.

The final source compilation matrix uses:

- Baseline: Spigot API `1.21.1-R0.1-SNAPSHOT`, WG `7.0.14`, WE `7.3.14`, Java 21.
- Modern: Spigot API `26.2-R0.1-SNAPSHOT` and `26.3-R0.1-SNAPSHOT`, WG `7.0.19`,
  WE `7.4.5`, Java 25. These are compile inputs, not a universal dependency recommendation.

Reproduce the modern compile in PowerShell:

```powershell
./gradlew clean compileJava '-PtargetJavaVersion=25' '-PspigotApiVersion=26.3-R0.1-SNAPSHOT' '-PworldGuardVersion=7.0.19' '-PworldEditVersion=7.4.5'
```

Then rebuild the distribution with `./gradlew clean test shadowJar` using the default
Java 21 target. Do not distribute a Java 25 test build as the Java 21 baseline JAR.
See the [runtime checklist](https://github.com/Alexisleder/LederProtections-Docs/wiki/GUI-Release-Checklist) for remaining checks.

## Optional integrations

### Geyser and Floodgate

Native forms are enabled by default in `bedrock-menus.yml`. Make the Geyser or Floodgate API available on the backend running LederProtections. A proxy-only installation may leave the backend unable to detect Bedrock players. Detection uses the API, never a name prefix.

Java players keep inventory menus. Bedrock players can also use inventory fallback. Permissions are checked on the server using the connected identity. No extra forms plugin or Bedrock resource pack is required.

Sources: [Floodgate API](https://geysermc.org/wiki/floodgate/api/),
[Geyser API](https://geysermc.org/wiki/geyser/api/),
[resource pack limitations](https://geysermc.org/wiki/geyser/faq/).

`/lep hooks` reports detected and enabled optional plugins. Detection does not
mean every feature is automatically integrated: Vault and PlaceholderAPI have
active integrations, while other detected plugins may currently provide only
compatibility status or a foundation for future work.

## Third-party protection-aware actions

LederProtections cannot safely intercept every action performed entirely inside
another plugin. For example, a sell-wand plugin may read and empty a chest
without firing a normal inventory-open event.

The other plugin should load [Public API](https://github.com/Alexisleder/LederProtections-Docs/wiki/Public-API) and call `canOpenContainer` before
reading, selling or removing items. It can similarly use `canBreakBlock`,
`canPlaceBlock` and `canInteractWithBlock`. Invalid/unloaded inputs fail closed.

If an integration does not call the API, cooperation from that plugin's author
is required; there is no reliable global listener that can infer every custom
plugin action after the fact.

## Production checks

After an update, run `/lep version`, `/lep hooks` and `/lep check`, then test
stone creation/removal, GUIs, rules, public visits, holograms and each optional
integration used by the server.
