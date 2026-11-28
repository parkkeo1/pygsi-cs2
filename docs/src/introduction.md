# Introduction

pygsi is a Python library to interface with CS2's Game State Integration.

[Game State Integration][gsi] (GSI) is built into Counter-Strike 2. You give CS2 a config file with a URL, and while you play, it sends that URL HTTP POST requests with JSON about the current map, round, and player. pygsi runs the server that receives them. It parses each payload into typed [Pydantic] models, keeps the latest state for each player it tracks, and compares each payload with the one before to work out what happened, such as a round starting, the bomb going down, or a kill. Then it calls the async handlers you've registered for those events:

```python
@gsi.on_local_player_kill
async def on_kill(
    player_id: str, old: PlayerMatchStats | None, new: PlayerMatchStats
) -> None:
    print(f"Kill! That's {new.kills} this match")
```

pygsi is for players, not spectators or observers. CS2 sends observers much more, such as every player's position and who carries the bomb, but none of it reaches a player's own client, so pygsi only models what a player's client sends. [Limitations](./reference/limitations.md) lists what's missing.

## Status

pygsi is in active development, so expect breaking changes between minor versions before 1.0.

## Who This Book Is For

This book is for Python developers who want their code to react to CS2 games, whether that's a stats tracker, a Discord bot, a stream overlay, or lights that flash when the bomb is planted. We assume you're comfortable with `async def` and `await`. You don't need to know anything about GSI.

Start with [Installation and CS2 Setup](./installation.md) and the [Quick Start](./quick-start.md), which get a script running against a real game. The Guide explains when each event fires and what state you can read, and you can read its chapters in any order. The Reference lists every class and field.

[gsi]: https://developer.valvesoftware.com/wiki/Counter-Strike:_Global_Offensive_Game_State_Integration
[Pydantic]: https://docs.pydantic.dev/
