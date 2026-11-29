# Limitations

This page lists what pygsi doesn't do.

Some of these limits come from CS2, which sends a player much less than it sends an observer. The rest are pygsi's own.

## What CS2 Doesn't Send Players

Some GSI components only carry data for spectators and observers, such as casters and tournament tools:

- `allplayers`, `allplayers_state`, `allplayers_match_stats`, `allplayers_weapons`, and `allplayers_position`, with data on every player in the match
- `bomb`, with the bomb's position and carrier
- `allgrenades`, with every grenade in the air
- `phase_countdowns`, with the timers for each phase
- `player_position`, with the player's position

During a match, a player's own client sends nothing for these components, so pygsi doesn't model them.

This also means pygsi can't say who the player killed, who killed them, or who planted the bomb. None of the components a player gets carry that information.

The draft [CS2 GSI spec](./cs2-gsi-spec.md) lists every component and what CS2 sends for each.

## What pygsi Doesn't Do

- **Handlers must be async.** There's no support for plain `def` handlers.
- **`run()` owns the event loop.** It calls `uvicorn.run`, which creates its own loop and blocks. To share a process with other async code, such as a Discord bot, pygsi has to run in its own thread.
- **The config file's `auth` block is ignored.** CS2 can send a token with each payload, but pygsi doesn't check it. Anyone who can reach the server can send it payloads. That's one more reason to bind it to `127.0.0.1` whenever CS2 runs on the same machine.
- **Handler signatures aren't type-checked.** The decorators accept any async function, so a handler with the wrong signature only shows up at runtime, as an error in the log.
- **Weapons aren't modeled.** CS2 sends a player's weapons in the `player_weapons` component, but pygsi doesn't read it.
- **Nothing is saved.** State lives in memory and is gone when the process stops.
