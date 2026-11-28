# Quick Start

In this chapter, we'll write a script that prints a line when a round starts or ends, when we get a kill, and when we die. Along the way, we'll meet the server, event handlers, and game state, which the Guide covers in more depth. We assume you've installed pygsi and added the config file from [Installation and CS2 Setup](./installation.md).

## The Server

Everything starts with a `GSIServer`, which receives the payloads from CS2. We tell it whose game to follow by passing a SteamID64:

```python
from pygsi import GSIServer

gsi = GSIServer(player_ids="76561198000000000")
```

Payloads from any other player are ignored. The server listens on port 4213 unless we pass `port=`, and that port has to match the `uri` in the config file.

## Handlers

Next, we register a handler for each event we care about. A handler is an `async def` function with a decorator from the server:

```python
from pygsi import PlayerMatchStats


@gsi.on_local_player_kill
async def kill(
    player_id: str, old: PlayerMatchStats | None, new: PlayerMatchStats
) -> None:
    print(f"Kill! That's {new.kills} this match")
```

Every handler gets three arguments. `player_id` is the SteamID64 of the player the event is about. `old` and `new` are one slice of the game state, before and after the payload that set off the event. Kill handlers get the player's `PlayerMatchStats`, round handlers get `RoundState`, and so on, and `old` is `None` when pygsi has nothing to compare with yet. [Events](./events.md) lists each event with its types.

## The Whole Script

Here's the full script, with a handler for the start and end of each round and one for our death:

```python
from pygsi import GSIServer, PlayerMatchStats, PlayerState, RoundState

gsi = GSIServer(player_ids="76561198000000000")  # your SteamID64


@gsi.on_round_start
async def round_start(player_id: str, old: RoundState | None, new: RoundState) -> None:
    state = gsi.state
    if state is not None and state.map is not None:
        print(f"Round {state.map.round} started on {state.map.name}")


@gsi.on_round_end
async def round_end(player_id: str, old: RoundState | None, new: RoundState) -> None:
    print(f"Round over, {new.winning_team} won")


@gsi.on_local_player_kill
async def kill(
    player_id: str, old: PlayerMatchStats | None, new: PlayerMatchStats
) -> None:
    print(f"Kill! That's {new.kills} this match")


@gsi.on_local_player_death
async def death(player_id: str, old: PlayerState | None, new: PlayerState) -> None:
    print("We died")


gsi.run()
```

In `round_start`, we read `gsi.state`, the latest full `GameState` for the player we track. It's there whenever we want it, not only inside a handler, and [Game State](./state.md) covers what's in it. The last line, `gsi.run()`, starts the server and blocks until we stop it with Ctrl+C.

Let's save it as `main.py` and run it:

```sh
python main.py
```

Now we start CS2 and join a match. Any mode works, including a practice match with bots. pygsi skips warmup, so nothing prints until the match goes live. After that, we'll see something like this:

```text
Round 1 started on de_dust2
Kill! That's 1 this match
We died
Round over, T won
```

If nothing shows up, check that CS2 was started after the config file was in place, and that the SteamID64 in the script is yours.

The repository's [`example/`](https://github.com/parkkeo1/pygsi-cs2/tree/main/example) folder has a longer script that logs every event.
