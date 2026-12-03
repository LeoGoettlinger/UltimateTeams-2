<p align="center">
  <img src="https://cdn.modrinth.com/data/cached_images/d66d2a90b55e0718094cb76a914bb58b06695e67.png" alt="UltimateTeams" width="900">
</p>

<p align="center">
  A lightweight, configurable teams plugin for modern Minecraft servers — with shared storage, team relations, economy features, and cross-server synchronization.
</p>

<p align="center">
  <a href="https://github.com/LeoGoettlinger/UltimateTeams-2/actions/workflows/build.yml"><img alt="Build status" src="https://github.com/LeoGoettlinger/UltimateTeams-2/actions/workflows/build.yml/badge.svg"></a>
  <a href="https://modrinth.com/plugin/ultimate-teams"><img alt="Modrinth" src="https://img.shields.io/badge/Download-Modrinth-00AF5C?logo=modrinth&logoColor=white"></a>
  <a href="https://bstats.org/plugin/bukkit/UltimateTeams/18842"><img alt="bStats" src="https://img.shields.io/badge/Stats-bStats-2E8B57"></a>
  <a href="https://discord.gg/qASBT4YcZE"><img alt="Discord" src="https://img.shields.io/badge/Support-Discord-5865F2?logo=discord&logoColor=white"></a>
  <a href="LICENSE"><img alt="License" src="https://img.shields.io/badge/License-GPL--3.0-blue"></a>
</p>

<p align="center">
  <a href="https://modrinth.com/plugin/ultimate-teams">Download</a> ·
  <a href="https://ultimateteams.gitbook.io/ultimateteams-docs">Documentation</a> ·
  <a href="https://modrinth.com/plugin/ultimate-teams/gallery">Gallery</a> ·
  <a href="https://discord.gg/qASBT4YcZE">Support</a> ·
  <a href="https://github.com/LeoGoettlinger/UltimateTeams-2/issues">Issues</a>
</p>

---

## Contents

- [Overview](#overview)
- [Compatibility](#compatibility)
- [Installation](#installation)
- [Optional integrations](#optional-integrations)
- [Cross-server setup](#cross-server-setup)
- [Commands](#commands)
- [Permissions](#permissions)
- [PlaceholderAPI](#placeholderapi)
- [Building from source](#building-from-source)
- [Support and contributing](#support-and-contributing)
- [Credits and license](#credits-and-license)

## Overview

UltimateTeams gives players a complete team system without sacrificing server performance. Players can create and manage teams, invite members, configure roles, establish allies or enemies, share ender chests, use team homes and warps, maintain a team bank, and chat privately.

The plugin supports standalone servers as well as synchronized multi-server networks. Database work is performed asynchronously, and Folia is supported natively.

### Highlights

- **Team management** — creation, renaming, invitations, managers, ownership transfer, MOTDs, prefixes, and configurable team limits.
- **Relations and combat** — allies, enemies, and per-team friendly-fire controls.
- **Shared storage** — one or more configurable team ender chests with live viewer synchronization, backups, and rollback tools.
- **Homes and warps** — team homes and multiple named warps, with optional HuskHomes integration.
- **Economy** — creation costs, join fees, deposits, withdrawals, and shared team balances through Vault.
- **Communication** — dedicated team chat, ally chat, and staff chat spy.
- **Graphical interface** — configurable management GUIs and a paginated team browser.
- **Cross-server operation** — real-time synchronization through a relational database and Plugin Messaging or Redis.
- **Permissions and placeholders** — granular permission nodes, PlaceholderAPI expansion, and optional LuckPerms contexts.
- **Bedrock support** — automatic Floodgate integration when enabled.

<p align="center">
  <img src="https://cdn.modrinth.com/data/cached_images/be59361ea48c350f68566f613ed176c19c266504.png" alt="UltimateTeams in-game interface" width="900">
</p>

## Compatibility

| Component | Supported |
| --- | --- |
| Minecraft | **26.1–26.3** |
| Server software | **Paper**, **Folia**, and compatible forks |
| Java | **Java 25** |
| Databases | H2, SQLite, MySQL, MariaDB, PostgreSQL |
| Cross-server brokers | Redis, Plugin Messaging |

> [!IMPORTANT]
> Spigot is not supported by current UltimateTeams releases. Use Paper, Folia, or a compatible fork. Minecraft 26.x requires Java 25.

The plugin keeps `api-version: 26.1` so one build can run across the supported 26.x range, while it is compiled and checked against the current Paper 26.3 API.

## Installation

1. Install **Java 25** and a supported Paper/Folia 26.x server.
2. Download the latest UltimateTeams JAR from [Modrinth](https://modrinth.com/plugin/ultimate-teams) or a successful [GitHub Actions build](https://github.com/LeoGoettlinger/UltimateTeams-2/actions/workflows/build.yml).
3. Place the JAR in the server's `plugins/` directory.
4. Start the server once to generate the configuration files.
5. Stop the server, review the generated files in `plugins/UltimateTeams/`, and configure the database and optional integrations.
6. Start the server and run `/teamadmin about` to verify the installation.

Generated configuration files:

- `config.yml` — general settings, database, networking, economy, teams, and integrations
- `messages.yml` — all player-facing messages
- `teamgui.yml` — GUI layouts, materials, names, and lore

> [!TIP]
> H2 is recommended over SQLite for local storage. MariaDB is recommended over MySQL for remote storage. Always back up the plugin data and database before an update or migration.

For upgrades from legacy versions, follow the [migration documentation](https://ultimateteams.gitbook.io/ultimateteams-docs/setup/legacy-migration).

## Optional integrations

UltimateTeams detects supported plugins automatically. Install only the integrations your server needs.

| Integration | Purpose |
| --- | --- |
| [PlaceholderAPI](https://www.spigotmc.org/resources/placeholderapi.6245/) | Exposes team and player placeholders |
| Vault | Enables team economy features through the server's economy provider |
| LuckPerms | Provides optional team-related contexts |
| [HuskHomes](https://modrinth.com/plugin/huskhomes) | Handles team teleportation, including network-aware teleportation |
| Floodgate | Recognizes and manages Bedrock players |

## Cross-server setup

Cross-server mode synchronizes team data between multiple backend servers.

Requirements:

1. Use **MySQL, MariaDB, or PostgreSQL** on every server.
2. Point every server at the same database and use matching table settings.
3. Enable cross-server mode in `config.yml`.
4. Select a message broker:
   - **Redis** — recommended for reliable, scalable synchronization.
   - **Plugin Messaging** — suitable for proxy networks; configure the proxy's Bukkit messaging channel correctly.
5. Keep relevant gameplay settings consistent across all backend servers.

See the [full documentation](https://ultimateteams.gitbook.io/ultimateteams-docs) before enabling a production network.

## Commands

The main command is `/team` by default and can be changed in `config.yml` (a restart is required after changing it).

### Player commands

| Command | Description |
| --- | --- |
| `/team` or `/team gui` | Open the team interface |
| `/team help` | Show command help |
| `/team create <name>` | Create a team |
| `/team rename <new-name>` | Rename the current team |
| `/team disband` | Begin team disbanding |
| `/team invite <player>` | Invite a player |
| `/team invite accept` | Accept a pending invitation |
| `/team invite deny` | Deny a pending invitation |
| `/team leave` | Leave the current team |
| `/team kick <player>` | Remove a member |
| `/team promote <player>` | Promote a member to manager |
| `/team demote <player>` | Demote a manager |
| `/team transfer <player>` | Transfer team ownership |
| `/team info` | Display team information |
| `/team list` | Browse all teams |
| `/team prefix <prefix>` | Change the team chat prefix |
| `/team motd set <message>` | Set the team MOTD |
| `/team motd disable` | Disable the team MOTD |
| `/team pvp <true\|false>` | Configure friendly fire |
| `/team ally add <team>` | Add an allied team |
| `/team ally remove <team>` | Remove an allied team |
| `/team enemy add <team>` | Mark a team as an enemy |
| `/team enemy remove <team>` | Remove an enemy relation |
| `/team permissions add <permission>` | Give managers a team capability |
| `/team permissions remove <permission>` | Remove a manager capability |

### Homes, warps, storage, and economy

| Command | Description |
| --- | --- |
| `/team sethome` | Set the team home |
| `/team home` | Teleport to the team home |
| `/team delhome` | Delete the team home |
| `/team setwarp <name>` | Create a team warp |
| `/team warp <name>` | Teleport to a team warp |
| `/team delwarp <name>` | Delete a team warp |
| `/team echest [number]` | Open a shared team ender chest |
| `/team deposit <amount>` | Deposit into the team bank |
| `/team withdraw <amount>` | Withdraw from the team bank |
| `/team fee` | View the current join fee |
| `/team fee set <amount>` | Set the join fee |
| `/team fee disable` | Disable the join fee |
| `/invites enable` | Accept team invitations |
| `/invites disable` | Block team invitations |

### Chat commands

| Command | Aliases | Description |
| --- | --- | --- |
| `/tc <message>` | `/teamchat`, `/tchat` | Send a team-only message |
| `/ac <message>` | `/allychat`, `/achat` | Send a message to the team and its allies |
| `/chatspy` | `/teamchatspy`, `/tchatspy` | Toggle staff chat monitoring |

### Administrative commands

The administrative command is `/teamadmin`, with `/ta` as an alias.

| Command | Description |
| --- | --- |
| `/teamadmin about` | Display plugin and environment information |
| `/teamadmin reload` | Reload configuration and message files |
| `/teamadmin team disband <team>` | Disband any team |
| `/teamadmin team join <player> <team>` | Force a player to join a team |
| `/teamadmin team transfer <team> <player>` | Transfer ownership administratively |
| `/teamadmin echest add <team> <rows\|chest\|doublechest>` | Add shared storage |
| `/teamadmin echest remove <team> <chest>` | Remove an entire shared chest |
| `/teamadmin echest removechest <team> <chest>` | Remove an entire shared chest (explicit alias) |
| `/teamadmin echest removerow <team> <chest> <rows>` | Remove rows from shared storage |
| `/teamadmin echest list <team>` | List a team's shared chests |
| `/teamadmin echest see <team> <chest>` | Inspect a shared chest |
| `/teamadmin echest backups <team> <chest>` | List available backups |
| `/teamadmin echest rollback <team> <chest> <backup>` | Restore a backup safely |
| `/teamadmin echest forcerollback <team> <chest> <backup>` | Restore a backup without the normal safety check |
| `/teamadmin echest backupall <team>` | Back up all chests for a team |
| `/teamadmin migrate` | Access legacy migration tools |
| `/teamadmin echest migrate` | Access ender-chest migration tools |

## Permissions

`ultimateteams.player` is granted by default and includes the normal player permission set. Administrative permissions default to server operators.

<details>
<summary><strong>Player permission nodes</strong></summary>

- `ultimateteams.player`
- `ultimateteams.team.gui`
- `ultimateteams.team.create`
- `ultimateteams.team.create.usecolors`
- `ultimateteams.team.rename`
- `ultimateteams.team.warp`
- `ultimateteams.team.setwarp`
- `ultimateteams.team.delwarp`
- `ultimateteams.team.disband`
- `ultimateteams.team.invite.send`
- `ultimateteams.team.invite.accept`
- `ultimateteams.team.invite.deny`
- `ultimateteams.team.sethome`
- `ultimateteams.team.delhome`
- `ultimateteams.team.home`
- `ultimateteams.team.pvp`
- `ultimateteams.team.enemy.add`
- `ultimateteams.team.enemy.remove`
- `ultimateteams.team.ally.add`
- `ultimateteams.team.ally.remove`
- `ultimateteams.team.leave`
- `ultimateteams.team.kick`
- `ultimateteams.team.list`
- `ultimateteams.team.transfer`
- `ultimateteams.team.prefix`
- `ultimateteams.team.tag.usecolors`
- `ultimateteams.team.info`
- `ultimateteams.team.promote`
- `ultimateteams.team.demote`
- `ultimateteams.team.echest`
- `ultimateteams.team.permissions.add`
- `ultimateteams.team.permissions.remove`
- `ultimateteams.team.deposit`
- `ultimateteams.team.withdraw`
- `ultimateteams.team.fee.see`
- `ultimateteams.team.fee.set`
- `ultimateteams.team.fee.disable`
- `ultimateteams.team.motd.set`
- `ultimateteams.team.motd.disable`
- `ultimateteams.team.motd.usecolors`
- `ultimateteams.max_members.<amount>`
- `ultimateteams.max_warps.<amount>`
- `ultimateteams.teamchat`
- `ultimateteams.allychat`
- `ultimateteams.invites.enable`
- `ultimateteams.invites.disable`

</details>

<details>
<summary><strong>Administrative and bypass permission nodes</strong></summary>

- `ultimateteams.admin.about`
- `ultimateteams.admin.reload`
- `ultimateteams.admin.migrate`
- `ultimateteams.admin.team.disband`
- `ultimateteams.admin.team.join`
- `ultimateteams.admin.team.transfer`
- `ultimateteams.admin.echest.add`
- `ultimateteams.admin.echest.remove`
- `ultimateteams.admin.echest.list`
- `ultimateteams.admin.echest.see`
- `ultimateteams.admin.echest.backup`
- `ultimateteams.admin.echest.rollback`
- `ultimateteams.admin.echest.migrate`
- `ultimateteams.bypass.pvp`
- `ultimateteams.bypass.homecooldown`
- `ultimateteams.bypass.chatcooldown`
- `ultimateteams.bypass.warpcooldown`
- `ultimateteams.chat.spy`

</details>

## PlaceholderAPI

Install [PlaceholderAPI](https://www.spigotmc.org/resources/placeholderapi.6245/) to enable the bundled expansion. Placeholder names are case-insensitive.

| Placeholder | Value |
| --- | --- |
| `%ultimateteams_team_name%` | Team name |
| `%ultimateteams_team_name_raw%` | Team name without color formatting |
| `%ultimateteams_team_prefix%` | Formatted team prefix |
| `%ultimateteams_team_owner%` | Owner name |
| `%ultimateteams_team_role%` | Player's role in the team |
| `%ultimateteams_team_online_members_count%` | Online member count |
| `%ultimateteams_team_members_count%` | Total member count |
| `%ultimateteams_team_max_members%` | Player's effective team-size limit |
| `%ultimateteams_team_allies_count%` | Ally count |
| `%ultimateteams_team_enemies_count%` | Enemy count |
| `%ultimateteams_team_balance%` | Team bank balance |
| `%ultimateteams_team_balance_<team>%` | Balance of a named team |
| `%ultimateteams_team_fee%` | Current join fee |
| `%ultimateteams_team_fee_status%` | Whether a join fee is enabled |
| `%ultimateteams_team_motd%` | Team MOTD |
| `%ultimateteams_team_pvp%` | Friendly-fire state |
| `%ultimateteams_team_home_set%` | Whether a team home exists |
| `%ultimateteams_team_home_world%` | Team home world |
| `%ultimateteams_team_home_x%` | Team home X coordinate |
| `%ultimateteams_team_home_y%` | Team home Y coordinate |
| `%ultimateteams_team_home_z%` | Team home Z coordinate |
| `%ultimateteams_team_kills_total%` | Combined player kills |
| `%ultimateteams_team_deaths_total%` | Combined deaths |
| `%ultimateteams_is_in_team%` | Whether the player belongs to a team |
| `%ultimateteams_is_in_team_<player>%` | Whether a named cached player belongs to a team |
| `%ultimateteams_player_invites_status%` | Whether the player accepts invitations |
| `%ultimateteams_player_team_chat_talking%` | Whether team-chat mode is active |
| `%ultimateteams_player_ally_chat_talking%` | Whether ally-chat mode is active |

Legacy placeholder spellings such as `%ultimateteams_teamName%` remain supported.

## Building from source

Requirements: Git and JDK 25. The Gradle wrapper downloads the required Gradle version automatically.

```bash
git clone https://github.com/LeoGoettlinger/UltimateTeams-2.git
cd UltimateTeams-2
./gradlew clean build
```

The deployable shaded plugin is written to:

```text
build/libs/UltimateTeams-<version>.jar
```

Every push and pull request also runs the GitHub Actions build. Successful runs retain the plugin JAR as a downloadable workflow artifact for 30 days.

## Support and contributing

- Read the [documentation](https://ultimateteams.gitbook.io/ultimateteams-docs).
- Ask for help on [Discord](https://discord.gg/qASBT4YcZE).
- Report reproducible bugs through the [issue tracker](https://github.com/LeoGoettlinger/UltimateTeams-2/issues).
- Include the UltimateTeams version, exact server version, platform, relevant logs, and reproduction steps in bug reports.
- Contributions are welcome through focused pull requests. Run `./gradlew clean build` before submitting changes.

Please do not report support requests in reviews. Never post database passwords, Redis credentials, or other secrets publicly.

## Related project

Need a reporting and moderation plugin? See [UltimateReports](https://modrinth.com/plugin/ultimate-reports).

## Credits and license

UltimateTeams was originally based on **ClansLite** by Loving11ish and has since grown into an independent project with cross-server and modern server-platform support.

Licensed under the [GNU General Public License v3.0](LICENSE). See the license file for details.

<p align="center"><strong>Thank you for using UltimateTeams!</strong></p>
