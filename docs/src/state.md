# Game State

Handlers get a slice of the state, but sometimes we need more than that slice. A kill handler might want to know the map, for instance. pygsi keeps the latest full state for each player it tracks, and we can read it at any time.

## Reading State

`gsi.state` returns the tracked player's latest `GameState`, or `None` before the first payload arrives:

```python
from pygsi import GSIServer, PlayerMatchStats

gsi = GSIServer(player_ids="76561198000000000")


@gsi.on_local_player_kill
async def kill(
    player_id: str, old: PlayerMatchStats | None, new: PlayerMatchStats
) -> None:
    state = gsi.state
    if state is not None and state.map is not None:
        print(f"Kill on {state.map.name}, round {state.map.round}")
```

A `GameState` has three parts, and each one can be `None`:

- `map`, a `MapState` with the map's name, mode, phase, round number, and score.
- `round`, a `RoundState` with the round's phase, the bomb's status, and the winner.
- `player`, a `Player` with the tracked player's name, team, `PlayerState`, and `PlayerMatchStats`.

[Types](./reference/types.md) lists every field. All of them are Pydantic models, so `model_dump()` and `model_dump_json()` work on them.

`gsi.state` only works with one tracked player, and raises `RuntimeError` with more than one. [Multiple Players](./multiple-players.md) covers `gsi.states`, which works either way.

## Which Payloads Count

CS2 sends payloads all the time, including in menus and during warmup. pygsi stores a payload, and runs handlers for it, only when all of these hold:

- It has a `map` block, so the player is on a map.
- Its `provider` is one of the players we track.
- The map's phase is `live` or `gameover`.

Everything else is dropped, and the stored state stays as it was. That includes warmup, the menus, and `intermission`, the break at halftime. During halftime, `gsi.state` still shows the last payload from before it.

> [!NOTE]
> `map.round` is the number of the current round, starting at 1. CS2 itself counts the rounds already played, starting at 0, so pygsi adds one.

## Spectating After Death

When the tracked player dies, CS2 moves their camera to a teammate, and its payloads start carrying that teammate's data in the `player` block. pygsi catches this by comparing the `player` block's SteamID with the `provider`'s, and when they differ, it sets `player` to `None`.

So while the player is dead and spectating, `state.player` is `None`, and the local player events don't fire, while the map and round still update. That means `state.player` is always the tracked player or nothing, never someone else.
