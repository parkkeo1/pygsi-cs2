# Multiple Players

One server can follow several players at once. Each player runs CS2 on their own machine, and each of them has the same config file, pointing at the same server.

## Tracking Several Players

To track more than one player, we pass a list of SteamID64s:

```python
from pygsi import GSIServer, RoundState

gsi = GSIServer(player_ids=["76561198000000001", "76561198000000002"])


@gsi.on_round_end
async def round_end(player_id: str, old: RoundState | None, new: RoundState) -> None:
    print(f"{player_id}: round over, {new.winning_team} won")
```

Each handler call is about one player, and `player_id` says which one.

> [!WARNING]
> Each player's `uri` has to reach the server from their own machine. `127.0.0.1` only works for the player on the machine that runs the server.
>
> Everyone else needs that machine's address in their `uri`. The server also has to listen on that address, which it does by default. See [`GSIServer`](./reference/gsi-server.md) for the `host` setting.

## Per-Player State

pygsi keeps each player's state separate from everyone else's. It's available through `gsi.states`, a dictionary that maps each SteamID64 to that player's `GameState`. A player's value is `None` until pygsi stores their first payload.

This loop prints each player's kills:

```python
for steamid, state in gsi.states.items():
    if state is not None and state.player is not None:
        print(steamid, state.player.match_stats.kills)
```

The `gsi.state` shortcut raises `RuntimeError` when more than one player is tracked, because it has no way to know whose state to return.

## Routing

When a payload arrives, pygsi reads its `provider` block to decide whose it is. That block always names the CS2 client that sent the payload.

pygsi doesn't use the `player` block for this. When a player dies and spectates someone, their `player` block switches to the person they're watching (see [Spectating After Death](./state.md#spectating-after-death)).

Because routing only looks at `provider`, two tracked players in the same match never mix up their states. That holds even when one of them is watching the other.
