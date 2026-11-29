# Events

CS2 doesn't send events. Each payload is a snapshot of the game as it is at that moment, with no record of what changed since the last one.

So pygsi works out the events itself. It compares each payload with the last one it stored for the same player. For example, if the round's phase was `freezetime` in the old payload and is `live` in the new one, a round has started.

Every event has a decorator on `GSIServer`, and every handler takes the same three arguments. The first is the `player_id` the event is about. Then come `old` and `new`, the slice of state from before and after the payload.

This table lists each event, when it fires, and the type of its slice:

| Event | Fires when | `old` and `new` |
|---|---|---|
| `on_round_start` | The round's phase becomes `live` | `RoundState` |
| `on_round_end` | The round's phase goes from `live` to `over` | `RoundState` |
| `on_bomb_planted` | The bomb becomes `planted` | `RoundState` |
| `on_bomb_defused` | The bomb goes from `planted` to `defused` | `RoundState` |
| `on_bomb_exploded` | The bomb goes from `planted` to `exploded` | `RoundState` |
| `on_map_start` | The first live payload of a new map | `MapState` |
| `on_map_end` | The map's phase goes from `live` to `gameover` | `MapState` |
| `on_local_player_kill` | The player's match kills go up | `PlayerMatchStats` |
| `on_local_player_assist` | The player's match assists go up | `PlayerMatchStats` |
| `on_local_player_mvp` | The player's MVPs go up | `PlayerMatchStats` |
| `on_local_player_death` | The player's health drops to 0 | `PlayerState` |
| `on_state_update` | Every payload pygsi stores | `GameState` |

The type of `old` always allows `None`, but only four events ever pass it: `on_round_start`, `on_bomb_planted`, `on_map_start`, and `on_state_update`. They do that when pygsi has no earlier state to compare with. The other events only fire as the result of a comparison, so their `old` is always set.

## Handlers

A handler is an `async def` function, and one event can have as many handlers as we like.

Each decorator returns the function it was given, unchanged. That means decorators can be stacked, so that one function handles several events:

```python
from pygsi import GSIServer, RoundState

gsi = GSIServer(player_ids="76561198000000000")


@gsi.on_bomb_defused
@gsi.on_bomb_exploded
async def bomb_done(player_id: str, old: RoundState | None, new: RoundState) -> None:
    print(f"The bomb is {new.bomb}")
```

Here, `bomb_done` runs when a planted bomb is either defused or explodes. To find out which one happened, it looks at `new.bomb`.

## Rounds

`on_round_start` fires when the round's phase becomes `live`. Usually, that's the moment freeze time ends.

If the script starts in the middle of a round, though, the first payload pygsi sees is already live. In that case, the event fires on that first payload, with `old` set to `None`.

When the phase goes from `live` to `over`, `on_round_end` fires. The team that won is in `new.winning_team`.

## The Bomb

The bomb events fire for every bomb in the player's match. It doesn't matter who planted or defused it.

`on_bomb_planted` fires as soon as `round.bomb` becomes `planted`, even on the first payload pygsi sees.

The other two events are stricter. `on_bomb_defused` and `on_bomb_exploded` only fire when the payload before them had a planted bomb. If pygsi starts after a plant, it never reports how that bomb ends.

## Maps

pygsi ignores warmup, so `on_map_start` fires when warmup ends, not when the map loads.

The first time it fires is on the first live payload pygsi sees for the player, with `old` set to `None`. After that, it fires on the first live payload of each new map, with `old` set to the map before.

pygsi treats a map as new when any of these is true:

- The last payload it stored was at `gameover`.
- The map's name is different.
- Fewer rounds have been played than on the last map it stored.

The third check is there for a player who leaves a match early and joins another. That player never sends a `gameover` payload, and the next match might be on the same map. The check still has a gap: if the new match is on the same map and has played at least as many rounds as the old one, pygsi can't tell the two matches apart.

When a new map starts, pygsi doesn't compare anything with the old map. The round and bomb events treat the new map's first payload as if it were the first payload pygsi had seen.

At the end of the map, the phase goes from `live` to `gameover`, and `on_map_end` fires. The final score is in `new`.

A `gameover` payload doesn't fire any other event except `on_state_update`, even when other things changed in it. `on_state_update` runs first.

## The Local Player

The kill, assist, and MVP events watch the player's match totals in `PlayerMatchStats`. Each one fires when its total goes up.

If two kills land in the same payload, there's still only one event. In that case, `new.kills` is 2 higher than `old.kills`.

These events compare with the last payload that had the player's own data on the current map, so they never fire on the first payload pygsi sees. That comparison has a useful side effect: assists and MVPs earned while the player was dead and spectating still count. Each one fires as soon as the player's own data comes back, with `old` set to their stats from before they died.

`on_local_player_death` fires when health goes from above 0 to exactly 0. It fires once for each death and stays quiet while the player is dead.

## State Updates

When none of the other events fit, there's `on_state_update`. It fires for every payload pygsi stores, and it gets the whole `GameState` from before and after.

For example, this handler prints the player's money after every payload:

```python
from pygsi import GameState


@gsi.on_state_update
async def money(player_id: str, old: GameState | None, new: GameState) -> None:
    if new.player is not None:
        print(f"${new.player.state.money}")
```

[Game State](./state.md) explains which payloads pygsi stores and which ones it skips.

## Order

One payload can set off several events. The last kill of a round, for example, also ends the round. When that happens, pygsi runs the events in this order:

1. `on_state_update`
2. `on_map_start`
3. `on_round_start` or `on_round_end`
4. The bomb events
5. The local player events

Each event finishes before the next one starts. Within a single event, though, pygsi runs all of its handlers at the same time with `asyncio.gather` and waits for every one of them.

By the time any handler runs, `gsi.states` already holds the new state.
