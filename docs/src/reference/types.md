# Types

Every type on this page can be imported from `pygsi`.

The models are Pydantic models. The enums are `StrEnum`s, so each member compares equal to its string value. For example, `RoundPhase.LIVE == "live"` is `True`.

## GameState

The full state of one player's game.

| Field | Type | Meaning |
|---|---|---|
| `map` | `MapState \| None` | The map and the score |
| `round` | `RoundState \| None` | The current round |
| `player` | `Player \| None` | The tracked player, or `None` when the payload has no data for them, such as while they're dead and spectating |

## MapState

| Field | Type | Meaning |
|---|---|---|
| `name` | `str` | The map's name, such as `"de_dust2"` |
| `mode` | `str` | The game mode, such as `"competitive"` |
| `phase` | `MapPhase` | The map's phase |
| `round` | `int` | The number of rounds finished, plus one. During a round, that's the round's number. |
| `team_ct_score` | `int` | Rounds won by CT |
| `team_t_score` | `int` | Rounds won by T |
| `round_wins` | `dict[str, str]` | How each round was won, by round number, such as `{"1": "ct_win_elimination"}`. Empty unless the config has `map_round_wins`. |

## RoundState

| Field | Type | Meaning |
|---|---|---|
| `phase` | `RoundPhase` | The round's phase |
| `bomb` | `BombStatus \| None` | The bomb's status, or `None` if it isn't planted |
| `winning_team` | `Team \| None` | The team that won the round, set once the phase is `over` |

## Player

| Field | Type | Meaning |
|---|---|---|
| `steamid` | `str` | The player's SteamID64 |
| `name` | `str` | The player's name |
| `team` | `Team` | The player's team |
| `activity` | `Activity \| None` | What the player is doing in the game client |
| `state` | `PlayerState` | Health, money, and so on |
| `match_stats` | `PlayerMatchStats` | Totals for the match |

## PlayerState

| Field | Type | Meaning |
|---|---|---|
| `health` | `int` | Health, from 0 to 100 |
| `armor` | `int` | Armor, from 0 to 100 |
| `helmet` | `bool` | Whether the player has a helmet |
| `flashed` | `int` | How flashed the player is, from 0 to 255 |
| `smoked` | `int` | How far inside a smoke the player is, from 0 to 255 |
| `burning` | `int` | How much the player is burning, from 0 to 255 |
| `money` | `int` | Money |
| `round_kills` | `int` | Kills this round |
| `round_killhs` | `int` | Headshot kills this round |
| `equip_value` | `int` | The total value of the player's equipment |

## PlayerMatchStats

| Field | Type | Meaning |
|---|---|---|
| `kills` | `int` | Kills this match |
| `assists` | `int` | Assists this match |
| `deaths` | `int` | Deaths this match |
| `mvps` | `int` | MVPs this match |
| `score` | `int` | Score this match |

## Enums

| Enum | Members |
|---|---|
| `MapPhase` | `WARMUP` (`"warmup"`), `LIVE` (`"live"`), `INTERMISSION` (`"intermission"`), `GAMEOVER` (`"gameover"`) |
| `RoundPhase` | `FREEZETIME` (`"freezetime"`), `LIVE` (`"live"`), `OVER` (`"over"`) |
| `BombStatus` | `PLANTED` (`"planted"`), `DEFUSED` (`"defused"`), `EXPLODED` (`"exploded"`) |
| `Team` | `T` (`"T"`), `CT` (`"CT"`) |
| `Activity` | `PLAYING` (`"playing"`), `MENU` (`"menu"`), `TEXT_INPUT` (`"textinput"`) |

pygsi only stores payloads from live and finished maps (see [Game State](../state.md#which-payloads-count)). A stored `MapState` therefore always has the phase `LIVE` or `GAMEOVER`.
