# CS2 Game State Integration Spec

> [!NOTE]
> This spec is a draft. It will change as more CS2 payloads are captured and the open items get settled.

Valve has never published a spec for CS2's Game State Integration. The only official document is [Valve's CS:GO page][valve]. CS2 kept the same mechanism and the same config format, so that page still mostly applies.

This spec starts from Valve's page and checks each claim against payloads that CS2 actually sent.

Each fact is tagged with its evidence:

- **[V]** [Valve's page][valve]. It was written for CS:GO. The live page blocks automated clients, so it was read through the [Internet Archive][valve-archive].
- **[C]** Payloads captured from CS2, stored in pygsi's [`tests/fixtures.json`](https://github.com/parkkeo1/pygsi-cs2/blob/main/tests/fixtures.json). Most come from a practice match against bots on `de_dust2` (`provider.version` 14141), and one comes from a community server. Their `previously` and `added` blocks were stripped before they were saved. [C] also covers what pygsi's git history records about earlier runs against CS2, cited by commit.
- **[B]** u/Bkid's [Game State Integration: A Very Large and In-Depth Explanation][bkid] (2019), a detailed write-up built from payloads captured in CS:GO. Much of CS:GO's GSI carried over unchanged, so it's the best guide where CS2 data is missing. Each [B] fact still needs a CS2 payload to confirm it, though.

When the sources disagree, the captured payloads and pygsi's tested behavior win. Valve comes next, then [B].

Anything not yet confirmed in CS2 is marked _open_ and listed under [Open Items](#4-open-items). Where [B] covers an open item, its answer is the expected one. When only other GSI implementations suggest something, it's listed as a lead to check, not as a fact.

## Structure

These are the keys a payload can have. Fields marked [C] have been seen in a CS2 payload, and the others come from Valve's descriptions of the components.

```text
payload
+-- auth                           [V] only with an "auth" block in the config
+-- provider                       [C]
|   +-- name, appid, version, steamid, timestamp
+-- map                            [C]
|   +-- mode, name, phase, round, num_matches_to_win_series
|   +-- team_ct, team_t
|   |   +-- score, name, flag, consecutive_round_losses,
|   |       timeouts_remaining, matches_won_this_series
|   +-- round_wins                 [C] with map_round_wins
|       +-- "1", "2", ...
+-- round                          [C]
|   +-- phase, bomb, win_team
+-- player                         [C]
|   +-- steamid, name, observer_slot, team, activity
|   +-- clan                       [V] open
|   +-- state                      [C] with player_state
|   |   +-- health, armor, helmet, flashed, smoked, burning, money,
|   |       round_kills, round_killhs, equip_value
|   +-- weapons                    [C] with player_weapons
|   |   +-- weapon_0, weapon_1, ...
|   |       +-- name, paintkit, type, state,
|   |           ammo_clip, ammo_clip_max, ammo_reserve
|   +-- match_stats                [C] with player_match_stats
|       +-- kills, assists, deaths, mvps, score
+-- allplayers, bomb, phase_countdowns, grenades
|                                  [V] observer-only, open
+-- previously                     [V] old values of what changed
+-- added                          [V] keys that weren't there before
```

## 1. The Config File

When CS2 starts, it reads every file named `gamestate_integration_<name>.cfg` in `game/csgo/cfg/`, and it sends updates to each one [V][C].

A file saved with a UTF-8 BOM doesn't load. The console lists the files that did load [V].

Valve's sample for a player's own client [V]:

```text
"Console Sample v.1"
{
 "uri" "http://127.0.0.1:3000"
 "timeout" "5.0"
 "buffer"  "0.1"
 "throttle" "0.5"
 "heartbeat" "60.0"
 "auth"
 {
   "token" "CCWJu64ZV3JHDT8hZc"
 }
 "output"
 {
   "precision_time" "3"
   "precision_position" "1"
   "precision_vector" "3"
 }
 "data"
 {
   "provider"            "1"
   "map"                 "1"
   "round"               "1"
   "player_id"           "1"
   "player_state"        "1"
   "player_weapons"      "1"
   "player_match_stats"  "1"
 }
}
```

### Endpoint Settings [V]

| Key | Default | Meaning |
|---|---|---|
| `uri` | none | Where the game sends its POST requests. For an `https` URI, the Steam client uses TLS and validates the server's certificate. |
| `timeout` | 1.1 s | How long the game waits for a response. After a timeout, the request counts as failed, and the next one sends the full state with no deltas. |
| `buffer` | 0.1 s | After a change, the game collects more changes for this long and reports them together. `0.0` turns buffering off. |
| `throttle` | 1.0 s | The game sends nothing for at least this long after a 2xx response. |
| `heartbeat` | not given | The game sends a request this long after the last 2xx response, even if nothing changed. |

The game expects a 2xx response. It doesn't send a new request while one is still in flight [V].

Valve doesn't say what a non-2xx response does, beyond counting the request as failed. If an endpoint never sees a `previously` or `added` block, the game is probably treating every request as failed [V].

### auth [V]

Optional. Each field in the config's `auth` block is sent to the endpoint as a JSON string field, which lets the endpoint check where the payload came from. Valve recommends pairing it with `https`. _Open._

### output [V]

Optional. Sets how many digits after the decimal point the game sends: `precision_time` for durations such as countdowns and lifetimes, `precision_position` for positions, and `precision_vector` for vectors such as velocity and forward direction.

### data Components

Each component turns on one part of the payload. Valve's list [V]:

| Component | What it adds | Who gets it |
|---|---|---|
| `provider` | The client sending the payload | Everyone |
| `map` | Mode, map, phase, and score | Everyone |
| `map_round_wins` | How each round so far was won | Everyone |
| `round` | Round phase, bomb state, round winner | Everyone |
| `player_id` | Name, SteamID, clan tag, observer slot, team | Everyone |
| `player_state` | Health, armor, flashes, kills this round, and so on | Everyone |
| `player_weapons` | Equipped weapons, ammo, and weapon state | Everyone |
| `player_match_stats` | Kills, assists, deaths, MVPs, score | Everyone |
| `player_position` | Position and forward direction of the spectated player | Observers only |
| `allplayers_id`, `allplayers_state`, `allplayers_match_stats`, `allplayers_weapons`, `allplayers_position` | The `player_*` data for every player | Observers only |
| `bomb` | Where the bomb is, who's carrying it, whether it's dropped | Observers only |
| `phase_countdowns` | Time left in the current phase, and which phase | Observers only |
| `allgrenades` | Every grenade's owner, position, velocity, type, lifetime, and effect time | Observers only |

An observer is a client that's spectating a match, watching GOTV, or watching a demo.

A player in a match gets nothing from the observer-only components [V]. In practice, that means a player's payloads have no bomb timer and no data on other players.

## 2. The Payload

Each request is an HTTP POST with a JSON body. The body holds the full current state of every component in the config.

It also holds two blocks that compare it with the last payload that got a 2xx response [V]:

- `previously` holds the old values of the data that changed.
- `added` holds the root fields that are in the new state but weren't in the old one.

A component with no data at the moment is left out [C]. In the main menu, for example, a payload has `provider` and a `player` with only `steamid`, `name`, and `activity`. During warmup, it has a `map` but no `round` [C].

### provider [C]

| Field | Type | Seen in CS2 |
|---|---|---|
| `name` | string | `"Counter-Strike: Global Offensive"`, unchanged in CS2 |
| `appid` | int | `730` |
| `version` | int | `14141` |
| `steamid` | string | The SteamID64 of the client that sent the payload. It stays the same while the player spectates someone else. |
| `timestamp` | int | Unix time in seconds |

### map [C]

| Field | Type | Seen in CS2 |
|---|---|---|
| `mode` | string | `competitive`. Other modes are _open_. |
| `name` | string | `de_dust2` |
| `phase` | string | `warmup`, `live`, `gameover`. Valve also lists `intermission`, for halftime [V], which is _open_. |
| `round` | int | The number of rounds already finished. It's `0` in the first round and goes up as soon as a round's phase becomes `over`. At `gameover` it equals the total rounds played. |
| `num_matches_to_win_series` | int | `0` |
| `team_ct`, `team_t` | object | See below |
| `round_wins` | object | Only with `map_round_wins`. The keys are round numbers starting at `"1"`. |

Each team object has these fields:

| Field | Type | Seen in CS2 |
|---|---|---|
| `score` | int | Rounds won |
| `name` | string | `"CounterTerrorists"`, `"Terrorists"` |
| `flag` | string | A country code, such as `"us"` or `"de"` |
| `consecutive_round_losses` | int | |
| `timeouts_remaining` | int | `1` |
| `matches_won_this_series` | int | `0` |

`name` and `flag` are strings, and the other team fields are ints. The community-server payload has the same shape and types as the ones from the practice match [C].

The `round_wins` values seen so far are `ct_win_elimination`, `t_win_elimination`, and `t_win_bomb`. Other win conditions, such as a defuse or the timer running out, are _open_.

### round [C]

| Field | Type | Seen in CS2 |
|---|---|---|
| `phase` | string | `freezetime`, `live`, `over` |
| `bomb` | string | `planted`, `exploded`. Left out until the bomb is planted. Valve also lists `defused` [V], which is _open_. |
| `win_team` | string | `CT` or `T`. Present once the phase is `over`. |

### player [C]

After the player dies, CS2 fills `player` with the data of the teammate they're spectating. `provider.steamid` stays the same. The only way to tell the two cases apart is to compare `player.steamid` with `provider.steamid` [C].

Bots have short IDs such as `"503"`, not SteamID64s [C].

| Field | Type | Seen in CS2 |
|---|---|---|
| `steamid` | string | |
| `name` | string | |
| `observer_slot` | int | Present for the local player as well as a spectated teammate, such as `5` and `9`. |
| `team` | string | `T`. `CT` hasn't been captured in this field yet, though it appears in `round.win_team`. |
| `activity` | string | `playing`, `menu`. [B] adds `textinput`, for the console, which is _open_. |
| `clan` | string | The clan tag [V]. _Open._ |

`player.state`, with `player_state`:

| Field | Type | Seen in CS2 |
|---|---|---|
| `health` | int | `0` to `100` |
| `armor` | int | `0` seen |
| `helmet` | bool | `false` seen |
| `flashed` | int | `0` seen. How flashed the player is. |
| `smoked` | int | `0` seen. How far inside a smoke the player is. |
| `burning` | int | `0` seen. How much the player is burning. |
| `money` | int | |
| `round_kills` | int | Kills this round |
| `round_killhs` | int | Headshot kills this round |
| `equip_value` | int | The value of everything the player has |

Ranges for `flashed`, `smoked`, and `burning` aren't in Valve's page and haven't been measured yet.

`player.weapons`, with `player_weapons`, is an object with the keys `weapon_0`, `weapon_1`, and so on. Each weapon has:

| Field | Type | Seen in CS2 |
|---|---|---|
| `name` | string | `weapon_ak47`, `weapon_deagle`, `weapon_glock`, `weapon_knife_t`, `weapon_c4`, `weapon_smokegrenade` |
| `paintkit` | string | The skin's internal name, such as `cu_desert_eagle_corroden`, or `default` |
| `type` | string | `Rifle`, `Pistol`, `Knife`, `Grenade`, `C4` |
| `state` | string | `active`, `holstered`, `reloading` |
| `ammo_clip` | int | Rounds in the magazine. Left out for knives, grenades, and the C4. |
| `ammo_clip_max` | int | Magazine size, left out in the same cases. |
| `ammo_reserve` | int | Reserve ammo. A grenade has this field and nothing else about ammo. |

`player.match_stats`, with `player_match_stats`: `kills`, `assists`, `deaths`, `mvps`, `score`, all ints.

### Observer-Only Blocks

Valve names these blocks and says what they contain [V]. None of them has been captured from CS2, though, so their exact fields aren't known yet:

- `allplayers`: the `player_*` data for every player.
- `bomb`: the bomb's position, its carrier, and whether it's dropped.
- `phase_countdowns`: the time left in the current phase and which phase it is.
- `grenades`, from `allgrenades`: each grenade's owner, position, velocity, type, lifetime, and effect time.

## 3. Behavior

- **Snapshots, not events.** Every payload is the full state, so events have to be worked out by comparing payloads, or from `previously` and `added` [V].
- **One request at a time.** The game waits for each response before it sends the next request, so a slow endpoint delays every update after it [V].
- **Spectating after death.** Once the player dies, `player` switches to the teammate they're watching, and `provider` doesn't change [C].
- **Round counter.** `map.round` goes up as soon as a round is `over`, not when the next round starts [C].
- **No kill feed.** No component says who killed whom, or with what [V].

## 4. Open Items

Each of these needs a captured payload, or a test against a real client, before the spec can state it as fact. Where other GSI implementations expect something, it's listed as a lead.

### Protocol

1. **Non-2xx responses.** Valve says a failed request makes the next one send the full state, but not whether the game slows down or stops after repeated failures. pygsi always answers `200` to be safe.
2. **`heartbeat` default.** Valve gives none. [B]: 30 s.
3. **The shape of `previously` and `added`.** Valve describes them in words only, and the captured payloads had them stripped. [B]: `previously` mirrors the payload's nesting with only the changed fields, such as `{"player": {"state": {"flashed": 24}}}`, and `added` marks each new key with `true`, such as `{"player": {"clan": true}}`.
4. **`auth` in the payload.** [B]: the config's `auth` fields arrive as strings, and the key doesn't have to be `token`.
5. **A provider-only config.** [B]: a change to `provider.timestamp` alone doesn't trigger a request, so such a config only gets heartbeats.

### Values Not Yet Seen

6. **`map.mode`.** Only `competitive` is captured. [B]: `casual`, `deathmatch`, `gungameprogressive`, `scrimcomp2v2`. Leads for CS2: `wingman` in place of `scrimcomp2v2`, `custom`, `workshop`, `new_user_training`, `retakes`, `survival`.
7. **`map.phase`.** [V][B]: `intermission` during halftime.
8. **`round.bomb`.** [V][B]: `defused`.
9. **`round.phase`.** Only `freezetime`, `live`, and `over` are captured. [B]: `freezetime` also covers team timeouts.
10. **`round_wins`.** Only `ct_win_elimination`, `t_win_elimination`, and `t_win_bomb` are captured. [B]: `ct_win_defuse`, `ct_win_time`. Leads: `ct_win_rescue`, `t_win_time`.
11. **`player.team`.** Only `T` is captured in this field. [B]: `T` or `CT`.
12. **`player.activity`.** [B]: `textinput` while the console is open. It describes the client itself, even while spectating.
13. **Weapon `type`.** [B]: `SniperRifle`, `Submachine Gun`. Leads: `Shotgun`, a machine gun type, and types for the Zeus, fists, melee weapons, and tablets.
14. **Ranges.** [B]: `flashed`, `smoked`, and `burning` run from `0` to `255`, and `burning` is `255` while on fire and then counts down after leaving it. `money` runs up to `16000` in competitive.
15. **`player.observer_slot`.** [B] numbers the slots 1 to 9, then 0, and says the field only appears while spectating. The captured payloads have it for the local player too, so the second part doesn't hold for CS2.

### Fields Not Yet Seen

16. **`player.clan`** [V]. [B]: left out when the player has no clan tag.
17. **`player.state`.** pygsi's first version modeled `round_totaldmg` and `defusekit`, and removed both because CS2 never sent them in real runs (commit `d72d174`) [C]. Those runs may not have included a CT with a kit, so `defusekit` could still appear then. Lead: `health_c4_preview`.
18. **`player.xpoverload`.** A lead only.
19. **`map`.** [B]: `current_spectators` and `souvenirs_total`.
20. **`tournamentdraft`.** A lead only: a block with pick and ban details for tournaments.
21. **Observer-only blocks.** [B] has examples of these:
    - `bomb` has `state` (`carried`, `dropped`, `planting`, `planted`, `defusing`, `defused`, and, per Valve's round values, `exploded`), `position`, `player` (the SteamID64 of whoever carries, plants, or defuses it), and `countdown`. `countdown` is the time to finish planting while `planting`, the time to explode while `planted`, and the time to finish defusing while `defusing`.
    - `phase_countdowns` has `phase` (the round phases plus `bomb`, `defuse`, and `warmup`) and `phase_ends_in`.
    - `player.spectarget`, `player.position`, and `player.forward` come with `player_position`.
    - Positions and vectors are `"x, y, z"` strings, and countdowns are strings such as `"39.8"`.
    - Leads: `allplayers` keyed by SteamID64, each value shaped like `player`, and `grenades` keyed by ID, with `owner`, `position`, `velocity`, `lifetime`, `type`, `effecttime`, and `flames`.

### Behavior

22. **Death and spectating.** Is the first payload after a death always the player's own data with `health` `0`, or can it already show the teammate? pygsi's death event depends on the first case.
23. **The `gameover` payload while spectating.** The captured `gameover` payload has no `player` block, so it's unclear whether one can show a teammate.

Most of these can be closed by one capture session with every component turned on. It should save each raw payload, with `previously` and `added` left in.

The session should cover a competitive match through halftime, a defuse, and a round lost on time. It should include a round as CT with a kit, armor, and a helmet, and a game each in casual, deathmatch, and wingman. Finally, it should include spectating a demo, to capture the observer-only blocks.

[valve]: https://developer.valvesoftware.com/wiki/Counter-Strike:_Global_Offensive_Game_State_Integration
[bkid]: https://www.reddit.com/r/GlobalOffensive/comments/cjhcpy/game_state_integration_a_very_large_and_indepth/
[valve-archive]: https://web.archive.org/web/2025/https://developer.valvesoftware.com/wiki/Counter-Strike:_Global_Offensive_Game_State_Integration
