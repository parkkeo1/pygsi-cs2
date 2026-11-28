# Multiple Players

One server can follow several players at once, which is handy for a group of friends or a team that wants stats for everyone. Each player runs CS2 on their own machine with the same config file, pointed at one shared server.

## Tracking Several Players

To track more than one player, we pass a list of SteamID64s:

```python
from pygsi import GSIServer, RoundState

gsi = GSIServer(player_ids=["76561198000000001", "76561198000000002"])


@gsi.on_round_end
async def round_end(player_id: str, old: RoundState | None, new: RoundState) -> None:
    print(f"{player_id}: round over, {new.winning_team} won")
```

Every handler already gets `player_id` as its first argument, so the same handlers work for one player or many.

> [!WARNING]
> Each player's `uri` has to reach the server from their machine. `127.0.0.1` only works for the player on the machine running the server. Everyone else needs that machine's address, and the server has to listen on it, which it does by default (see [`GSIServer`](./reference/gsi-server.md)).

## Per-Player State

Each player has their own state, kept apart from everyone else's. `gsi.states` is a dictionary from each SteamID64 to that player's `GameState`, or to `None` before their first payload:

```python
for steamid, state in gsi.states.items():
    if state is not None and state.player is not None:
        print(steamid, state.player.match_stats.kills)
```

`gsi.state`, the shortcut from [Game State](./state.md), raises `RuntimeError` when there's more than one player, because it can't know whose state we want.

## Routing

pygsi decides whose payload it got from the `provider` block, which always names the CS2 client that sent it. It doesn't use the `player` block, because that changes to someone else when the player dies and spectates (see [Spectating After Death](./state.md#spectating-after-death)).

So two tracked players in the same match never mix up their states, even when one spectates the other. A payload from a player who isn't in `player_ids` is dropped.
