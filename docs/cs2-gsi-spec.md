# CS2 Game State Integration Spec

Valve has never published a spec for CS2. The only official document is [the CS:GO wiki page][valve], and CS2 kept the same mechanism and config format. This spec puts that page together with what CS2 actually sends, as seen in pygsi's captured payloads and in the most complete community libraries. Its structure follows [antonpup/CounterStrike2GSI][antonpup], the most thorough of them.

Each fact carries a source tag:

- **[V]** [Valve's wiki page][valve], read from an [Internet Archive snapshot][valve-archive] because the live page blocks automated clients.
- **[F]** Real CS2 payloads in pygsi's `tests/fixtures.json`, captured in a practice match (`provider.version` 14141).
- **[A]** [antonpup/CounterStrike2GSI][antonpup], the C# library, read from its node source files.
- **[M]** [mverissimo/counter-strike-2-gsi][mverissimo], the TypeScript library, read from `packages/types/src/schema/index.ts`.
- **[Z]** [alebcj/cs2-gsi-z][cs2-gsi-z], the TypeScript library linked from Valve's page, read from `src/constants/enums.ts` and its differs.
- **[B]** u/Bkid's [Game State Integration: A Very Large and In-Depth Explanation][bkid] on r/GlobalOffensive (2019, CS:GO). It's the most detailed community write-up, built from captured payloads, with examples of `previously` and `added`.
- **[R]** Other Reddit posts and comments, including the replies to [B].

Where sources disagree, the entry says so. Anything with only [A], [M], or [Z] behind it hasn't been seen in a payload pygsi captured.

## Structure

Every block a payload can have, by JSON key. Blocks marked _(observer)_ only carry data for a client that's spectating, watching GOTV, or watching a demo.

```text
payload
+-- auth                         (only with an auth block in the config)
|   +-- token
+-- provider
|   +-- name, appid, version, steamid, timestamp
+-- map
|   +-- mode, name, phase, round
|   +-- team_ct
|   |   +-- score, name, flag, consecutive_round_losses,
|   |       timeouts_remaining, matches_won_this_series
|   +-- team_t
|   |   +-- ...
|   +-- num_matches_to_win_series
|   +-- current_spectators, souvenirs_total
|   +-- round_wins               (with map_round_wins)
|       +-- "1", "2", ... -> win condition
+-- round
|   +-- phase, bomb, win_team
+-- player
|   +-- steamid, name, clan, observer_slot, team, activity
|   +-- state                    (with player_state)
|   |   +-- health, armor, helmet, defusekit, flashed, smoked, burning,
|   |       money, round_kills, round_killhs, round_totaldmg, equip_value
|   +-- weapons                  (with player_weapons)
|   |   +-- weapon_0, weapon_1, ...
|   |       +-- name, paintkit, type, state,
|   |           ammo_clip, ammo_clip_max, ammo_reserve
|   +-- match_stats              (with player_match_stats)
|   |   +-- kills, assists, deaths, mvps, score
|   +-- spectarget, position, forward   (observer)
+-- allplayers                   (observer)
|   +-- <steamid> -> same shape as player
+-- bomb                         (observer)
|   +-- state, position, player, countdown
+-- phase_countdowns             (observer)
|   +-- phase, phase_ends_in
+-- grenades                     (observer, from allgrenades)
|   +-- <id>
|       +-- owner, position, velocity, lifetime, type, effecttime, flames
+-- tournamentdraft              ([A] only)
|   +-- state, eventid, stageid, teamid1, teamid2,
|       event, stage, team1, team2
+-- previously                   (old values of what changed)
+-- added                        (new keys, each set to true)
```

## 1. The Config File

CS2 reads every file named `gamestate_integration_<name>.cfg` in `game/csgo/cfg/` when it starts, and sends to each one it finds [V]. A file with a UTF-8 BOM doesn't load, and the console says which files did load [V]. Emptying the file (or leaving a single space) turns that integration off, and peripheral software that checks only for the file's existence won't recreate it [R].

```text
"name"
{
  "uri"       "http://127.0.0.1:3000"
  "timeout"   "5.0"
  "buffer"    "0.1"
  "throttle"  "0.5"
  "heartbeat" "60.0"
  "auth"   { "token" "CCWJu64ZV3JHDT8hZc" }
  "output" { "precision_time" "3"  "precision_position" "1"  "precision_vector" "3" }
  "data"   { "provider" "1"  "map" "1"  ... }
}
```

### Endpoint Settings [V]

| Key | Default | Meaning |
|---|---|---|
| `uri` | none | Where the game sends POST requests. For `https`, the Steam client uses TLS and validates the certificate. |
| `timeout` | 1.1 s | How long the game waits for a response. On a timeout, the request counts as failed, and the next one carries the full state without any deltas. |
| `buffer` | 0.1 s | After a change, the game collects more changes for this long and reports them together. `0.0` turns buffering off. |
| `throttle` | 1.0 s | The game sends nothing for at least this long after a 2xx response. |
| `heartbeat` | 30.0 s [B] | The game sends a request this long after the last 2xx response, even if nothing changed. Valve gives no default. |

The game expects a 2xx response, and **it doesn't send the next request while one is still in flight** [V]. Valve's page doesn't say what happens after a non-2xx response beyond counting the request as failed. If an endpoint never sees `previously` or `added` blocks, the game is probably treating every request as failed [V].

### auth [V]

Optional. Every field in the `auth` block is sent as a JSON string field, in an `auth` object in each payload. The key doesn't have to be `token`, since any keys are passed through [B], but `{"token": "..."}` is the usual form [M]. Valve recommends SSL when the block is used.

### output [V]

Optional. Sets the number of digits after the decimal point: `precision_time` for durations (countdown, lifetime, effecttime), `precision_position` for positions, and `precision_vector` for vectors such as velocity and forward.

### data Components

Valve's list, checked in 2018 [V]. Components marked observer-only send data only to a client that's spectating, watching GOTV, or watching a demo:

| Component | Content | Players get it? |
|---|---|---|
| `provider` | The client sending the payload | Yes |
| `map` | Mode, name, phase, round count, team stats | Yes |
| `map_round_wins` | `map.round_wins`, the history of round results | Yes |
| `round` | Round phase, bomb state, winning team | Yes |
| `player_id` | Name, SteamID, clan tag, observer slot, team | Yes |
| `player_state` | Health, armor, flashes, money, and so on | Yes |
| `player_weapons` | The weapons the player has, with ammo and state | Yes |
| `player_match_stats` | Kills, assists, deaths, MVPs, score | Yes |
| `player_position` | Position and forward direction of the spectated player | Observer-only |
| `allplayers_id`, `allplayers_state`, `allplayers_match_stats`, `allplayers_weapons`, `allplayers_position` | The `player_*` data for everyone | Observer-only |
| `bomb` | Bomb position, carrier, state, countdown | Observer-only |
| `phase_countdowns` | Time left in the current phase | Observer-only |
| `allgrenades` | Every grenade and inferno flame | Observer-only |
| `tournamentdraft` | Tournament pick and ban state | Unknown, only in [A] |

Players don't get the bomb timer, because people used it to decide whether a defuse was possible [R]. Several replies to [B] say Valve also delays the `round` data a player's client sends by a random amount, so `round.bomb` can't serve as a timer, while observers get it without delay [R]. [B] itself says the random offset was dropped once these components became observer-only, so treat the delay as unconfirmed. A player in a match never gets other players' positions, weapons, or money [R].

## 2. The Payload

Each request is an HTTP POST with a JSON body. It holds the **full** current state of every subscribed component, plus two delta blocks computed against the last payload that got a 2xx response [V]:

- `previously` holds the old values of whatever changed, and only those. If only `flashed` changed, `previously` is `{"player": {"state": {"flashed": 24}}}` [B].
- `added` marks the fields that are new since the old state, with `true` in place of the value, such as `{"player": {"clan": true}}` or `{"map": {"round_wins": {"19": true}}}` [B].

A change to `provider.timestamp` alone doesn't count as a change, so a config with only `provider` gets one payload per heartbeat [B].

A component the client has no data for is left out. For example, `map`, `round`, and most of `player` are missing in the main menu [F].

Top-level blocks: `provider`, `auth`, `map`, `round`, `player`, `allplayers`, `bomb`, `grenades` (from `allgrenades`), `phase_countdowns`, `tournamentdraft`, `previously`, `added` [V][A][M].

### provider [F]

| Field | Type | Notes |
|---|---|---|
| `name` | string | `"Counter-Strike: Global Offensive"`, even in CS2 [F] |
| `appid` | int | `730` |
| `version` | int | The game build, such as `14141` |
| `steamid` | string | The SteamID64 of the client that sent the payload. It never changes while spectating. |
| `timestamp` | int | Unix time in seconds |

### map [F]

| Field | Type | Notes |
|---|---|---|
| `mode` | string | See the enum below |
| `name` | string | Such as `de_dust2`. Workshop maps have their own names [M]. |
| `phase` | string | `warmup`, `live`, `intermission`, `gameover` [V][F] |
| `round` | int | Rounds finished so far. It's 0 in the first round, goes up as soon as a round is `over`, and equals the total at `gameover` [F]. [B] calls it the current round number, which is off by one during a round. |
| `team_ct`, `team_t` | object | See below |
| `num_matches_to_win_series` | int | `0` outside a series [F] |
| `round_wins` | object | Only with `map_round_wins`. Keys are round numbers starting at `"1"`, and values are win conditions. |
| `current_spectators` | int | Optional [M][Z] |
| `souvenirs_total` | int | Optional [M][Z] |

Team objects [F]: `score` (int), `name` (string, such as `"CounterTerrorists"`, or a team name in tournaments), `flag` (a country code such as `"us"`), `consecutive_round_losses` (int), `timeouts_remaining` (int), and `matches_won_this_series` (int). Community servers have sent some of these as strings instead of ints.

`map.mode` values: `casual`, `competitive`, `deathmatch`, `wingman` (`scrimcomp2v2` in older versions), `custom`, `workshop`, `gungameprogressive` (Arms Race), `new_user_training`, `retakes`, `survival`, `coopmission`, `skirmish`, `training`, `cooperative` [A][M][Z]. Only `competitive` is confirmed in pygsi's payloads [F].

`round_wins` values: `ct_win_elimination`, `ct_win_defuse`, `ct_win_time`, `ct_win_rescue`, `t_win_elimination`, `t_win_bomb`, `t_win_time` [A][F]. [M] also lists `t_win_bomb_elimination`.

### round

| Field | Type | Notes |
|---|---|---|
| `phase` | string | `freezetime`, `live`, `over` [V][F]. `freezetime` also covers team timeouts [B]. [M] also allows `warmup`, `intermission`, and `gameover`, which isn't confirmed. |
| `bomb` | string | Only present once planted: `planted`, `exploded`, `defused` [V][F] |
| `win_team` | string | `CT` or `T`, present once the phase is `over` [F] |

### player

With `player_id` on, a client that's spectating gets the **spectated** player here, not itself, and `provider.steamid` is the only reliable way to tell [F]. Bots have short IDs such as `"503"`, not SteamID64s [F].

| Field | Type | Notes |
|---|---|---|
| `steamid` | string | |
| `name` | string | |
| `clan` | string | The clan tag. Left out when the player has none [B]. |
| `observer_slot` | int | The key to press to watch this player, numbered 1 to 9, then 0 [B]. [B] says it only appears while spectating, but pygsi's payloads have it for the local player too [F]. |
| `team` | string | `CT` or `T` |
| `activity` | string | What the client itself is doing, even while spectating: `playing`, `menu`, or `textinput` (the console) [B][F] |
| `xpoverload` | int | [A] only |
| `state` | object | With `player_state` |
| `weapons` | object | With `player_weapons` |
| `match_stats` | object | With `player_match_stats` |
| `spectarget`, `position`, `forward` | string | Observer-only. Vectors arrive as `"x, y, z"` strings [A][M]. |

`player.state`:

| Field | Type | Notes |
|---|---|---|
| `health` | int | 0 to 100 |
| `armor` | int | 0 to 100 |
| `helmet` | bool | |
| `defusekit` | bool | Only present for CTs that have one [A]. [M] spells it `defuse_kit`, which isn't confirmed. |
| `flashed`, `smoked`, `burning` | int | 0 to 255 [A][B]. `burning` is 255 while on fire and then counts down to 0 after leaving the fire [B]. |
| `money` | int | 0 to 16000 in competitive [B] |
| `round_kills`, `round_killhs` | int | Kills and headshot kills this round |
| `round_totaldmg` | int | Damage dealt this round. Valve fixed missing flashbang and damage data in the 2023-10-17 update [R]. Not in pygsi's payloads. |
| `equip_value` | int | |
| `health_c4_preview` | int | [A] only |

`player.weapons` is an object with keys `weapon_0`, `weapon_1`, and so on [F]. Each weapon has:

| Field | Type | Notes |
|---|---|---|
| `name` | string | Such as `weapon_ak47`, `weapon_knife_t`, `weapon_c4` [F] |
| `paintkit` | string | The skin, or `default` [F] |
| `type` | string | `Knife`, `Pistol`, `Rifle`, `Grenade`, `C4` [F]. Also `Submachine Gun`, `Machine Gun`, `Shotgun`, `SniperRifle`, `StackableItem`, `Tablet`, `Fists`, `Breach Charge`, `Melee`, `Taser` [A][M][Z]. The libraries disagree on spacing, so match these loosely. |
| `state` | string | `active`, `holstered`, `reloading` [F] |
| `ammo_clip`, `ammo_clip_max`, `ammo_reserve` | int | Knives have none of these. Grenades only have `ammo_reserve`, the count held [B][F]. |

`player.match_stats` [F]: `kills`, `assists`, `deaths`, `mvps`, `score`, all ints.

### Observer-Only Blocks [A][M]

- `allplayers`: an object keyed by SteamID64, each value a `player` object.
- `bomb`: `state` (`carried`, `dropped`, `planting`, `planted`, `defusing`, `defused`, `exploded`), `position` (string), `player` (SteamID64 of the carrier, planter, or defuser, sent as a bare number in [B]'s examples), and `countdown` (string seconds: time to plant while `planting`, to explode while `planted`, and to defuse while `defusing`) [B].
- `phase_countdowns`: `phase` (`freezetime`, `live`, `over`, `bomb`, `defuse`, `warmup`, `timeout_t`, `timeout_ct`, and `paused` per [A]) and `phase_ends_in` (string seconds).
- `grenades`: keyed by grenade ID, each with `owner`, `position`, `velocity`, `lifetime`, `type` (`frag`, `flashbang`, `smoke`, `decoy`, `firebomb`, `inferno`), `effecttime`, and `flames` for infernos.

Several numbers here arrive as strings, such as `countdown`, `phase_ends_in`, and `lifetime` [M].

## 3. Behavior Worth Knowing

- **Snapshots, not events.** Every payload is the full state. Events have to be derived by comparing payloads, or from `previously` and `added` [V].
- **One request at a time.** The game waits for each response, so a slow endpoint delays every update after it [V].
- **Spectating after death.** Once the player dies, `player` switches to the teammate they're watching, while `provider` stays the same [F].
- **Round counter.** `map.round` goes up the moment a round is `over`, not when the next one starts [F].
- **Bots** have short numeric IDs [F].
- **No kill feed.** Nothing says who killed whom, with what, or how. Readers of [B] asked for exactly that, and nobody found a way [R].
- **Community servers** can send fields with different types, such as team values as strings [F].

## 4. Sources

- [V] Valve, Counter-Strike: Global Offensive Game State Integration: https://developer.valvesoftware.com/wiki/Counter-Strike:_Global_Offensive_Game_State_Integration
- [A] antonpup/CounterStrike2GSI: https://github.com/antonpup/CounterStrike2GSI
- [M] mverissimo/counter-strike-2-gsi: https://github.com/mverissimo/counter-strike-2-gsi
- [Z] alebcj/cs2-gsi-z: https://github.com/alebcj/cs2-gsi-z
- [B] u/Bkid's in-depth explanation (2019): https://www.reddit.com/r/GlobalOffensive/comments/cjhcpy/game_state_integration_a_very_large_and_indepth/
- [R] Replies to [B] about the random delay on player data: https://www.reddit.com/r/GlobalOffensive/comments/cjhcpy/game_state_integration_a_very_large_and_indepth/evf1dnp/ and https://www.reddit.com/r/GlobalOffensive/comments/cjhcpy/game_state_integration_a_very_large_and_indepth/evfqfs7/
- [R] CS2 release notes for 2023-10-17 (GSI flashbang and damage fix): https://www.reddit.com/r/cs2/comments/17ab41g/release_notes_for_10172023/
- [R] Bomb timer and other players' data aren't available to players: https://www.reddit.com/r/counterstrike2/comments/1fac2dy/what_are_the_rules_regarding_cheating_actually/lltk61t/ and https://www.reddit.com/r/counterstrike2/comments/1fac2dy/what_are_the_rules_regarding_cheating_actually/lltrljs/
- [R] Emptying a cfg file turns GSI off: https://www.reddit.com/r/GlobalOffensive/comments/1gvbnw4/ipc_calls_when_cs2_is_open/ly24dul/

[valve]: https://developer.valvesoftware.com/wiki/Counter-Strike:_Global_Offensive_Game_State_Integration
[valve-archive]: https://web.archive.org/web/2025/https://developer.valvesoftware.com/wiki/Counter-Strike:_Global_Offensive_Game_State_Integration
[antonpup]: https://github.com/antonpup/CounterStrike2GSI
[mverissimo]: https://github.com/mverissimo/counter-strike-2-gsi
[cs2-gsi-z]: https://github.com/alebcj/cs2-gsi-z
[bkid]: https://www.reddit.com/r/GlobalOffensive/comments/cjhcpy/game_state_integration_a_very_large_and_indepth/
