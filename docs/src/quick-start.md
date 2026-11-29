# Quick Start

Let's write a small script that follows our own game. It will print a line when a round starts or ends, when we get a kill, and when we die.

This chapter assumes pygsi is installed and the config file from [Installation and CS2 Setup](./installation.md) is in place.

Here's the whole script:

```python
from pygsi import GSIServer, PlayerMatchStats, PlayerState, RoundState

gsi = GSIServer(player_ids="76561198000000000")  # our SteamID64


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

There's a fair amount going on here, so let's go through it a piece at a time.

## Creating the Server

The script starts by creating a `GSIServer`:

```python
gsi = GSIServer(player_ids="76561198000000000")  # our SteamID64
```

The server is what receives the payloads from CS2. The `player_ids` argument tells it whose game to follow, so replace the placeholder with a real SteamID64.

By default, the server listens on port 4213. We could pass `port=` to pick another one, but whichever port we use has to match the `uri` in the config file.

## Registering Handlers

Next come the handlers. Each decorator registers an async function to run when one event happens. Here's the one for the end of a round:

```python
@gsi.on_round_end
async def round_end(player_id: str, old: RoundState | None, new: RoundState) -> None:
    print(f"Round over, {new.winning_team} won")
```

Every handler takes the same three arguments. The first, `player_id`, is the SteamID64 of the player the event is about. The other two, `old` and `new`, hold one slice of the game state, from before and after the payload that set off the event.

Which slice a handler gets depends on the event. Round handlers get a `RoundState`, kill handlers get a `PlayerMatchStats`, and so on. For a few events, such as the start of a round, `old` is `None` when pygsi has nothing to compare with yet. [Events](./events.md) has the full list.

## Reading the Full State

The `round_start` handler needs more than its slice, because it prints the round number and the map's name. Neither of those is in a `RoundState`, so it reads them from `gsi.state`:

```python
    state = gsi.state
    if state is not None and state.map is not None:
        print(f"Round {state.map.round} started on {state.map.name}")
```

`gsi.state` holds the latest full `GameState` for the player. It's `None` until pygsi stores its first payload, and any part of it can be `None` too, which is why the handler checks before using it.

We aren't limited to reading `gsi.state` from a handler. It can be read from anywhere. [Game State](./state.md) covers it in more detail.

## Running the Server

The last line starts the server:

```python
gsi.run()
```

`run()` blocks until we stop it with Ctrl+C.

Let's save the script as `main.py` and run it:

```sh
python main.py
```

Now we start CS2 and join a match. Any mode works, including a practice match with bots.

uvicorn logs a line for every request it gets, warmup included. Our own lines only start once the match goes live, because pygsi skips warmup. They look like this:

```text
Round 1 started on de_dust2
Kill! That's 1 this match
We died
Round over, CT won
```

If nothing shows up after warmup, check two things. CS2 has to be started after the config file is in place, and the SteamID64 in the script has to belong to the player.

The repository's [`example/`](https://github.com/parkkeo1/pygsi-cs2/tree/main/example) folder has a longer script that logs every event.
