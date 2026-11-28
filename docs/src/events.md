# Events

CS2 doesn't send events. Each payload is a snapshot of the game as it is right now, so pygsi works out the events itself by comparing each payload with the last one it stored for that player. When the round's phase was `freezetime` before and is `live` now, a round has started.

Every event has a decorator on `GSIServer`, and every handler takes the same three arguments: the `player_id` the event is about, then `old` and `new`, the slice of state before and after the payload. Here are all of them:

| Event | Fires when | `old` and `new` |
|---|---|---|
| `on_round_start` | The round's phase becomes `live` | `RoundState` |
| `on_round_end` | The round's phase goes from `live` to `over` | `RoundState` |
| `on_bomb_planted` | The bomb becomes `planted` | `RoundState` |
| `on_bomb_defused` | The bomb goes from `planted` to `defused` | `RoundState` |
| `on_bomb_exploded` | The bomb goes from `planted` to `exploded` | `RoundState` |
| `on_map_start` | The first live payload of a map | `MapState` |
| `on_map_end` | The map's phase goes from `live` to `gameover` | `MapState` |
| `on_local_player_kill` | The player's match kills go up | `PlayerMatchStats` |
| `on_local_player_assist` | The player's match assists go up | `PlayerMatchStats` |
| `on_local_player_mvp` | The player's MVPs go up | `PlayerMatchStats` |
| `on_local_player_death` | The player's health drops to 0 | `PlayerState` |
| `on_state_update` | Every payload pygsi stores | `GameState` |

In each case, `new` has the type in the table and `old` is that type or `None`.

## Handlers

A handler has to be an `async def` function, and pygsi awaits it. Synchronous functions aren't supported. We can register as many handlers for one event as we like, and the decorator returns the function unchanged, so one function can handle several events:

```python
from pygsi import GSIServer, RoundState

gsi = GSIServer(player_ids="76561198000000000")


@gsi.on_bomb_defused
@gsi.on_bomb_exploded
async def bomb_done(player_id: str, old: RoundState | None, new: RoundState) -> None:
    print(f"The bomb is {new.bomb}")
```

The rest of this chapter goes through the events in groups.

## Rounds

`on_round_start` fires when the round's phase becomes `live`. Usually that's the end of freeze time, but it also fires on the first payload pygsi sees during a live round, such as when we start the script in the middle of a match. In that case `old` is `None`.

`on_round_end` fires when the phase goes from `live` to `over`. By then, `new.winning_team` says who won the round.

## The Bomb

`on_bomb_planted` fires when `round.bomb` becomes `planted`, which includes the first payload pygsi sees after a plant. `on_bomb_defused` and `on_bomb_exploded` fire only when the bomb was `planted` in the payload before, so if pygsi starts after a plant, it doesn't report how that bomb ends.

These events come from the `round` component, so a player sees them for every bomb in their match, not only the ones they plant or defuse. CS2 doesn't say who planted or defused it.

## Maps

`on_map_start` fires on the first live payload of a map. That's either the first one pygsi sees for the player (`old` is `None`), or the first one after the last map ended (`old.phase` is `gameover`). Since pygsi ignores warmup, it fires when warmup ends, not when the map loads.

`on_map_end` fires when the map's phase goes from `live` to `gameover`, and `new` has the final score. A `gameover` payload fires only `on_map_end` and `on_state_update`, even if other things changed in the same payload.

## The Local Player

The four `on_local_player_*` events are about the tracked player only, never the people they play with or against.

The kill, assist, and MVP events fire when that count in the player's `PlayerMatchStats` goes up. They compare match totals, so if two kills land in one payload, the event fires once and `new.kills` is 2 higher than `old.kills`. They also need a payload before to compare with, which means they never fire on the first payload pygsi sees.

`on_local_player_death` fires when the player's health goes from above 0 to exactly 0. It doesn't fire again while they stay dead.

CS2 doesn't tell a player who they killed or who killed them, so pygsi can't either.

## State Updates

`on_state_update` fires for every payload pygsi stores, with the whole `GameState` before and after. It's the event to use when nothing else fits, for example to watch the player's money:

```python
from pygsi import GameState


@gsi.on_state_update
async def money(player_id: str, old: GameState | None, new: GameState) -> None:
    if new.player is not None:
        print(f"${new.player.state.money}")
```

[Game State](./state.md) explains which payloads pygsi stores and which it skips.

## Order

One payload can set off several events at once, like the last kill of a round that also ends it. pygsi runs them in this order:

1. `on_state_update`
2. `on_map_start`
3. `on_round_start` or `on_round_end`
4. The bomb events
5. The local player events

When an event has more than one handler, pygsi runs them at the same time with `asyncio.gather` and waits for all of them before it moves on to the next event. By the time any handler runs, `gsi.states` already holds the new state.
