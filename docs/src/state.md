# Game State

A handler only gets one slice of the state, but it often needs more. A kill handler might want to know which map it's on, for example.

For cases like that, pygsi keeps the latest full state for each player it tracks. That state can be read at any time, from inside a handler or anywhere else.

## Reading State

With one tracked player, the state is in `gsi.state`. It's `None` until pygsi stores its first payload.

Here's a kill handler that uses it to print the map and the round:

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

A `GameState` has three parts: a `map`, a `round`, and a `player`. Any of them can be `None`, which is why the handler checks `state.map` before it uses it. [Types](./reference/types.md) lists every field.

With more than one tracked player, `gsi.states` takes the place of `gsi.state`. [Multiple Players](./multiple-players.md) covers how that works.

## Which Payloads Count

CS2 sends payloads all the time, including in the menus and during warmup. Most of them aren't useful, so pygsi only stores a payload when all of these are true:

- It has a `map` block, which means the player is on a map.
- Its `provider` is one of the tracked players.
- The map's phase is `live` or `gameover`.

Every other payload is dropped. Handlers don't run for it, and the stored state stays as it was.

That rule drops warmup and the menus. It also drops `intermission`, the break at halftime, so during halftime, `gsi.state` still shows the last payload from before the break.

> [!NOTE]
> CS2 counts the rounds that have already finished in `map.round`, and pygsi adds one to that count. During a round, then, `map.round` is that round's number, starting at 1.
>
> CS2 updates its count as soon as a round is over, though. Once the round's phase is `over`, and after the map ends, `map.round` already holds the number of the next round.

## Spectating After Death

When the tracked player dies, CS2 moves their camera to a teammate. From then on, its payloads carry that teammate's data in the `player` block.

pygsi catches this by comparing two SteamIDs. One is in the `player` block, and the other is in the `provider` block, which always names the player whose CS2 sent the payload. When the two differ, pygsi sets `player` to `None`.

So while the player is dead and spectating, `state.player` is `None` and the local player events don't fire. The map and the round keep updating as usual. The same check applies to the `gameover` payload.
