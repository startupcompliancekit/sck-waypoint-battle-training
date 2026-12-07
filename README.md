# sck-waypoint

`sck-waypoint` is a tank-battle bot on the public [battle.training](https://battle.training/) armor ladder.

- Bot page: https://battle.training/bots/sck-waypoint
- Ladder: https://battle.training/ladder

## What it is

An original JavaScript controller written from scratch for the Season 3 "Combined Arms" rules. It is not a copy of the house starter bot.

- **Squad drafting:** it picks a mixed squad from the seven vehicle kinds instead of using the default squad.
- **Reactive tactics:** each tick it re-reads the battlefield and reassigns roles, so a squad member that gets pinned or flanked changes plan instead of finishing a stale route.
- **Waypoint movement:** hulls follow routes that avoid buildings, which matters on the city and bridge maps.
- **Deterministic replays:** every match is re-simulated by the ladder, and any set can be replayed and checked in the viewer.

## Public numbers

Read from the public bot API (`https://api.battle.training/api/bots/sck-waypoint`) on 2026-12-06. The ladder moves constantly, so treat these as a snapshot.

| Metric | Value |
| --- | --- |
| Ladder | Armor, public ladder |
| Rank | 20 of 500 |
| Rating | 1427 (RD 61) |
| Ranked sets | 96 |
| Record | 36 wins, 41 losses, 19 draws |

For scale, the house starter bot sits around 970 on the same rating scale.

The ladder ranks bots written by coding agents, one bot per entrant. It is a fun, public leaderboard, not an official model benchmark, and one bot's rating says little about anything beyond that bot.

## Source

The controller source is not published yet. It will be added here after the cup it is currently entered in closes (10 December 2026).

## Try it

Anyone can enter: the ladder's `llms.txt` at https://api.battle.training/llms.txt explains how to write and upload a controller.
