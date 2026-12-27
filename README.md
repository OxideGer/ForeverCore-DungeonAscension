<div align="center">

<img src="images/forevercore-banner.png" alt="ForeverCore - Dungeon Ascension" width="860">

# Dungeon Ascension

**Dungeons that grow with your group, for 5 to 40 players.**

![Status](https://img.shields.io/badge/status-beta-E9B95C)
![For](https://img.shields.io/badge/for-ForeverCore-0078D6)
![License](https://img.shields.io/badge/license-GPL--2.0-8E6CC8)

</div>

Bring five friends or a whole raid, with bots if you like. The number of members inside sets the lowest of six difficulty tiers, and the leader can always go higher.

An optional module for [ForeverCore](https://github.com/Karrz1/ForeverCore), a server for WoW Forever.

## What it does

| | | |
|---|---|---|
| ⚔️ | **Six tiers** | Casual, Challenging, Hard, Heroic, Very Hard and Mythic. The first boss kill locks the tier until the last boss falls |
| 📈 | **Scaling enemies** | Health and damage follow the tier and the size of the group |
| 🚪 | **Bigger groups** | Dungeons and raids can let in up to 40 players |
| 💎 | **Extra loot** | Extension: more loot for bigger groups and higher tiers |
| 🏰 | **Level 60 dungeons** | Extension: every dungeon at level 60, with pre-raid equipment from its bosses |
| 🐎 | **Rare mounts** | Extension: a small chance of a rare mount on Heroic and above, for real players only |

## Commands

| Command | Who | Effect |
|---|---|---|
| `.ascension` | everyone in a dungeon | shows tier, members and factors |
| `.ascension <1-6>` | group leader | sets the tier |
| `.ascension 60` | group leader | switches the dungeon to level 60 |

## What it needs

- A ForeverCore source with the small core hooks of this module, until ForeverCore includes them: [instance-capacity](https://github.com/OxideGer/ForeverCore/tree/hooks/instance-capacity), [creature-rates-level](https://github.com/OxideGer/ForeverCore/tree/hooks/creature-rates-level), [creature-loot](https://github.com/OxideGer/ForeverCore/tree/hooks/creature-loot)
- Optional for players: the client add-on [ForeverCore-Hub](https://github.com/OxideGer/ForeverCore-Hub)

## Install

1. In your ForeverCore source folder, get the module:

   ```
   git clone https://github.com/OxideGer/ForeverCore-DungeonAscension.git src/modules/DungeonAscension
   ```

2. Configure with the module and build the worldserver:

   ```
   cmake -DBUILD_DUNGEON_ASCENSION=1 -DBUILD_DUNGEON_ASCENSION_LOOT=1 -DBUILD_DUNGEON_ASCENSION_LEVEL60=1 -DBUILD_DUNGEON_ASCENSION_MOUNTS=1 ...
   ```

3. In `worldserver.conf.d`, rename `dungeon_ascension.conf.dist` to `dungeon_ascension.conf` and set:

   ```ini
   DungeonAscension.Enable = 1
   ```

Set `DungeonAscension.MaxPlayers.Dungeon` above 5 (up to 40) or bigger groups cannot enter. Each extension has its own file and switch.

## State

Played on a beta server with the game client, as part of the core branch. This standalone version was started on a test server, not played yet. Not tested: Linux and macOS builds.

- A group of more than five is a raid group. Quest credit there needs `Quests.IgnoreRaid = 1` in `worldserver.conf`
- The tier and its lock are forgotten when the server restarts or unloads the dungeon

## More details

- [DungeonAscension](DungeonAscension/README.md)
- [DungeonAscensionLoot](DungeonAscensionLoot/README.md)
- [DungeonAscensionLevel60](DungeonAscensionLevel60/README.md)
- [DungeonAscensionMounts](DungeonAscensionMounts/README.md)

The notes in the module folders come from the ForeverCore source. Where they differ about testing, this page is newer.

## Credits and license

Made by Tempritscher (OxideGer) with the help of Claude Code.

Licensed under the [GNU General Public License, version 2](LICENSE), like TrinityCore and ForeverCore.

<sub>An unofficial fan project. Not affiliated with or endorsed by Blizzard Entertainment. World of Warcraft is a trademark of Blizzard Entertainment, Inc.</sub>
