# GSIServer

`GSIServer` receives payloads from CS2, keeps the state of each tracked player, and runs event handlers. It's a small [FastAPI] app with one route, `POST /`, run by [uvicorn].

```python
class GSIServer:
    def __init__(
        self,
        player_ids: str | Sequence[str],
        port: int = 4213,
        host: str = "0.0.0.0",
    ) -> None: ...
```

| Parameter | Default | Meaning |
|---|---|---|
| `player_ids` | | The SteamID64 of each player to track, as one string or a sequence of strings. Payloads from other players are dropped. |
| `port` | `4213` | The port to listen on. It has to match the `uri` in the CS2 config file. |
| `host` | `"0.0.0.0"` | The address to listen on. The default listens on every network interface. |

> [!WARNING]
> With the default `host`, other machines on your network can send the server payloads too. If CS2 and pygsi run on the same machine, pass `host="127.0.0.1"`.

## Properties

`player_ids` is the `frozenset[str]` of tracked SteamID64s.

`states` is a `dict[str, GameState | None]` from each tracked SteamID64 to that player's latest state. A player's value is `None` until their first stored payload.

`state` is the latest `GameState | None` of the only tracked player. It raises `RuntimeError` when more than one player is tracked.

## Methods

`run()` starts the server with `uvicorn.run` and blocks until the process is interrupted. uvicorn creates and runs its own event loop, so `run()` can't be called from code that's already inside one.

## Event Decorators

Each decorator takes an async handler, registers it, and returns it unchanged. [Events](../events.md) explains when each one fires.

| Decorator | Handler signature |
|---|---|
| `on_round_start` | `(player_id: str, old: RoundState \| None, new: RoundState)` |
| `on_round_end` | `(player_id: str, old: RoundState \| None, new: RoundState)` |
| `on_bomb_planted` | `(player_id: str, old: RoundState \| None, new: RoundState)` |
| `on_bomb_defused` | `(player_id: str, old: RoundState \| None, new: RoundState)` |
| `on_bomb_exploded` | `(player_id: str, old: RoundState \| None, new: RoundState)` |
| `on_map_start` | `(player_id: str, old: MapState \| None, new: MapState)` |
| `on_map_end` | `(player_id: str, old: MapState \| None, new: MapState)` |
| `on_local_player_kill` | `(player_id: str, old: PlayerMatchStats \| None, new: PlayerMatchStats)` |
| `on_local_player_assist` | `(player_id: str, old: PlayerMatchStats \| None, new: PlayerMatchStats)` |
| `on_local_player_mvp` | `(player_id: str, old: PlayerMatchStats \| None, new: PlayerMatchStats)` |
| `on_local_player_death` | `(player_id: str, old: PlayerState \| None, new: PlayerState)` |
| `on_state_update` | `(player_id: str, old: GameState \| None, new: GameState)` |

Every handler returns `None`.

> [!NOTE]
> The decorators accept any async function, so a type checker won't catch a handler with the wrong signature. A mistake shows up at runtime instead, as an error in the log.

[FastAPI]: https://fastapi.tiangolo.com/
[uvicorn]: https://www.uvicorn.org/
