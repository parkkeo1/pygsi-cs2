# Installation and CS2 Setup

Getting pygsi running takes two steps. First, we install the package. Then we give CS2 a config file that tells it where to send its updates.

## Installing pygsi

pygsi needs Python 3.11 or newer. The package is called `pygsi-cs2` on PyPI, because the name `pygsi` was already taken, but it's imported as `pygsi`:

```sh
pip install pygsi-cs2
# or
uv add pygsi-cs2
```

## The Config File

When CS2 starts, it looks in its `cfg` folder for GSI config files. Any file whose name starts with `gamestate_integration_` and ends with `.cfg` counts.

Create one called `gamestate_integration_pygsi.cfg` in the `game/csgo/cfg/` folder of the CS2 install. On a default Steam install, that folder is here:

| OS | Folder |
|---|---|
| Windows | `C:\Program Files (x86)\Steam\steamapps\common\Counter-Strike Global Offensive\game\csgo\cfg\` |
| macOS | `~/Library/Application Support/Steam/steamapps/common/Counter-Strike Global Offensive/game/csgo/cfg/` |
| Linux | `~/.steam/steam/steamapps/common/Counter-Strike Global Offensive/game/csgo/cfg/` |

> [!WARNING]
> CS:GO kept these files in `csgo/cfg/`, but CS2 doesn't read that folder anymore. If CS2 is installed in a different Steam library folder, look under that folder's `steamapps/common/` instead.

Here's what goes in the file:

```text
"pygsi"
{
  "uri"       "http://127.0.0.1:4213"
  "timeout"   "5.0"
  "buffer"    "1.0"
  "throttle"  "1.0"
  "heartbeat" "30.0"

  "data"
  {
    "provider"            "1"
    "player_id"           "1"
    "player_state"        "1"
    "player_match_stats"  "1"
    "map"                 "1"
    "map_round_wins"      "1"
    "round"               "1"
  }
}
```

The `uri` is where CS2 sends its payloads. Port 4213 is pygsi's default. The address `127.0.0.1` means the server runs on the same machine as the game, so if the server runs somewhere else, put that machine's address here instead.

The next four settings control how often CS2 sends updates. All of them are in seconds:

| Setting | Meaning |
|---|---|
| `timeout` | How long CS2 waits for the server to respond. |
| `buffer` | How long CS2 collects changes before it sends them in one payload. |
| `throttle` | The shortest time between two payloads. |
| `heartbeat` | The longest time between two payloads, even when nothing changes. |

With these values, CS2 sends about one payload a second at most. If events arrive too late for what a script needs, lower `buffer` and `throttle`.

The `data` block picks which parts of the game state CS2 sends:

| Component | What CS2 sends |
|---|---|
| `provider` | The SteamID of the client that sent the payload |
| `player_id` | The player's name, SteamID, and team |
| `player_state` | Health, armor, money, flashes, kills this round, and more |
| `player_match_stats` | Kills, assists, deaths, MVPs, and score for the match |
| `map` | The map's name, mode, and phase, and each team's score |
| `map_round_wins` | How each round so far was won |
| `round` | The round's phase, the bomb's status, and the winning team |

Don't leave out `provider`. pygsi uses it to tell whose game a payload came from, and it can't work without it. [Multiple Players](./multiple-players.md) explains how.

CS2 only reads these files when it starts. After adding or changing one, restart CS2.

## Finding a SteamID64

pygsi identifies players by their _SteamID64_, the 17-digit number that starts with `7656`. To find one, type `status` in the CS2 console, or look the account up on [steamid.io](https://steamid.io).
