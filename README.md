# EQEmulator database with Trilogy support

The database of [proxeeus/Server](https://github.com/proxeeus/Server), the EQEmu fork with
Trilogy client support, ready to import: every table, view and function of the server, with the
game content (items, NPCs, spawns, loot, spells, factions, quests' data, rules, the bot and
playerbot systems) and no player data.

The tables that hold accounts, logins, characters, bots, guilds, logs and runtime state are
there but empty, so the server starts on a clean world. [TABLES.md](TABLES.md) lists every table
with its row count.

## What you need

- An EverQuest Trilogy client, your own copy: the 2001 client (`eqgame.exe` built 21 August
  2001), which this server is made for. No game files are in this repo. Play it on Windows, or as
  a native Apple silicon app with
  [everquest-trilogy-mac](https://github.com/proxeeus/everquest-trilogy-mac).
- The server: [proxeeus/Server](https://github.com/proxeeus/Server). The easiest way to run it is
  [eqemu-docker](https://github.com/proxeeus/eqemu-docker), which also brings the quests, plugins,
  lua_modules, maps and web tools; its README lists every repo of the stack.

## Use

With [eqemu-docker](https://github.com/proxeeus/eqemu-docker), nothing to do: on its first start,
when `import/` has no dump, it downloads this one.

By hand: `master.zip` holds a single `.sql` file. Import it into an empty database:

```sh
unzip -p master.zip '*.sql' | mariadb -u root -p your_database
```

Accounts are created on first login. To make yours a GM afterwards:
`UPDATE account SET status = 255 WHERE name = 'yourname';`

## This version

- Published: 2026-12-26
- Server build: pre-trilogy-merge-755-g399dfa9b0570-dirty
- db_version: 9284 / 9045
- 204 tables with rows (1431104 rows), 194 structure only, 13 views
