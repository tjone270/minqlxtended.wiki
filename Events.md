Hook one with `@minqlxtended.hook("name")`. See [Writing Plugins](Writing-Plugins) for
registration and return values.

`game_start`, `game_end`, `round_end`, `team_switch`, `kill` and `death` are read out of the
game module, so `zmq_stats_enable 1` is not required. The ZMQ listener is only needed by
plugins hooking the raw `stats` event.

### Players

| Event | Arguments |
| --- | --- |
| `player_connect` | `(player, is_bot)` |
| `player_loaded` | `(player)` |
| `player_disconnect` | `(player, reason)` |
| `player_spawn` | `(player)` |
| `team_switch_attempt` | `(player, old_team, new_team, target)` |
| `team_switch` | `(player, old_team, new_team)` |
| `userinfo` | `(player, changed, infostring)` |
| `kill` | `(victim, killer, mod)` |
| `death` | `(victim, killer, mod)` |
| `damage` | `(target, attacker, damage, dflags, mod)` |
| `weapon_fired` | `(player, weapon)` |
| `damage_applied` | `(target, attacker, health_lost, armor_lost, dflags, mod)` |
| `medal` | `(player, medal, total)` |
| `item_touch` | `(player, entity)` |
| `item_pickup` | `(player, item_name)` |
| `player_items_toss` | `(player)` |
| `player_think` | `(player, cmd)` |
| `input_anomaly` | `(player, kind, value, limit)` |
| `inactivity_warning` | `(player, seconds)` |
| `inactivity_kick` | `(player)` |
| `spectate_change` | `(player, previous, target)` |
| `objective` | `(player, kind, count)` |
| `kamikaze_use` | `(player)` |
| `kamikaze_explode` | `(player, is_used_on_demand)` |

`kill` fires only when another player was responsible; `death` always fires, with `killer`
`None` when nobody was. Changing team does not raise `death`.

`team_switch_attempt` comes from `SetTeam`, so cancelling prevents the switch outright. It
fires for admin puts, duel-queue promotion, follow-cycling and level exit as well as a player
typing `team X`. `target` is the raw argument, which tells a `follow1` from an ordinary
spectate. **Cancelling it to enforce a team lock blocks admins too.**

`damage` fires after the damage is applied, so the target's health already reflects it.
`attacker` is `None` for lava, a `trigger_hurt` or a fall, and is the target on self-damage.
It cannot be cancelled: `G_Damage` applies armour, powerups and scoring internally and takes
its direction and impact point by pointer. Damage to shootable world entities is filtered out.

`damage_applied` reports what a hit took off a player once armour, powerups, team protection
and the gametype were through with it. A hit that took nothing raises nothing.

`medal` carries the name the game publishes in its stats, such as `"EXCELLENT"`, and the
player's new total. It is the moment of the `PLAYER_MEDAL` stats event.

`item_touch` fires before the game decides whether a touch is a pickup, and cancelling it
leaves the item where it is. A player standing on an item they can't take touches it every
frame, so hook `item_pickup` for pickups.

`player_items_toss` fires when a player is about to drop their weapon and powerups, on death
or on leaving. Cancelling keeps all of it off the floor except a flag, which always drops.

`player_think` fires for every movement command the server runs, up to 125 a second for each
player. `cmd` is a `UserCommand` with `server_time`, `angles`, `buttons`, `weapon`, `forward`,
`right` and `up`. Keep its handlers to a field read or two.

`inactivity_warning` and `inactivity_kick` fire just before the game warns an idle player
(`g_inactivityWarning`) or removes them (`g_inactivity`). Cancelling either holds the game
back and restarts the player's timer from zero. `Player.reset_inactivity()` does the same at
any time.

`spectate_change` fires when who a player is watching changes; `previous` and `target` are
players, or `None` for watching nobody. Cancelling puts the player back on `previous` when
the change came from their own input. A change the game made for them, such as the followed
player leaving, is reported afterwards and stands.

`input_anomaly` fires when what a client sends goes over one of the [client input limits](Configuration#client-input-limits). `kind` is `"fps"`, `"time"` or `"fov"`, `value` is what was measured and `limit` is the cvar. It fires once, and again only after the player has spent a minute back under the limit. It can't be cancelled, and nothing is done to the player unless a handler does it.

All of these from `damage_applied` down are **gated** except `item_pickup`: the engine makes
no call into Python for them until a plugin hooks one, as `damage` and `weapon_fired` do.

### Player controls

| Attribute | Does |
| --- | --- |
| `Player.spectating` | The player being watched, or `None`. Assign a player, or `None` for free flight |
| `Player.spectate(target, force=False)` | The same as assigning. A player sitting out a round is kept to their own team unless `force` is set |
| `Player.spectate_lock` | Holds a spectator on a player until that player can no longer be followed. `None` lets go |
| `Player.speed` | Ground speed, 320 in most game types. Assign a number to hold the player at it, `None` to give it back to the game |
| `Player.gravity` | The gravity this one player falls with, 800 unless `g_gravity` says otherwise. Assign a number to hold it, `None` to give it back |
| `Player.speed_factor` | Scales movement speed, held or not. `1.0` is stock |
| `Player.air_control` | `True` or `False` to give or deny air control at every spawn, `None` for what the game gives |
| `Player.is_chatting` | Whether the player has the chat or console open |
| `Player.reset_inactivity()` | Restarts the inactivity timer |

The game writes `g_speed` and `g_gravity` into every player before each move, so a value put
straight into `gclient.ps.speed` or `gclient.ps.gravity` is gone a frame later. `Player.speed`
and `Player.gravity` are written back after the game's own, every move, until the player
disconnects or the map changes. The player's client predicts with the same numbers, so low
gravity for one player is smooth for that player. Speed takes 0 to 10000 and gravity -10000
to 10000; anything else raises `ValueError`.

```python
player.gravity = 100      # this player floats, nobody else does
player.speed = 480        # and runs half as fast again
player.gravity = None     # back to g_gravity
```

Changes made through `spectating`, `spectate()` and `spectate_lock` raise no
`spectate_change`. Writing `Player.weapon` only lasts if the client then selects that weapon;
the engine switches back to the one in the player's next command.

### Match

| Event | Arguments |
| --- | --- |
| `game_countdown` | `()` |
| `game_start` | `()` |
| `game_end` | `(aborted)` |
| `round_countdown` | `(round_number)` |
| `round_start` | `(round_number)` |
| `round_end` | `(round_number, winning_team, time)` |
| `flag_status` | `(team, status, player)` |
| `game_pause` | `(player, duration)` |
| `game_unpause` | `()` |
| `player_ready` | `(player, ready)` |
| `overtime` | `(length)` |
| `respawn_delay` | `(seconds)` |
| `team_lock` | `(team, locked)` |

`round_end` reports the winner by watching which team's score went up, so it behaves the same
in Clan Arena, Freeze Tag, Red Rover and Attack & Defend, and answers `None` on a draw. `time`
is the round's duration in milliseconds. Its round number is the one `round_start` gave.

`aborted` is true when the match ended without a result.

`flag_status` fires when a flag is taken, dropped or put back. `team` is whose flag it is
(`"red"`, `"blue"`, or `"free"` for the neutral flag), `status` is a `FlagStatus`, and
`player` is `None` when nobody did it, as when a dropped flag times out. **Gated**.

`game_pause` fires when play stops. `player` is who called it, or `None` when the server did.
`duration` is the timeout's length in seconds, or `0` for a pause with no end set.
`game_unpause` fires when play starts again, which is five seconds after `timein`.

`player_ready` fires when a player readies up or takes it back during warmup, whichever way it
happened: `readyup`, `allready` or the duel ready delay.

`overtime` fires each time the game adds overtime to a tied match, with the seconds added.
`respawn_delay` fires when the forced respawn delay changes, which is what
`g_suddenDeathRespawn` does after the time limit. The game has no other sudden death state.

`team_lock` fires when red or blue is locked or unlocked, whoever did it: the `lock` and
`unlock` commands, `Game.lock()`, a vote, or the game unlocking the teams itself. `team` is
`"red"` or `"blue"` and `locked` is the new state. Locking both raises it twice. A map change
or `map_restart` unlocks both teams without a word in the console, and that is reported too.
**Gated**.

All five are **gated**.

### Race

| Event | Arguments |
| --- | --- |
| `race_start` | `(player)` |
| `race_checkpoint` | `(player, index, time, delta)` |
| `race_finish` | `(player, time)` |
| `race_abort` | `(player)` |

Times are milliseconds into the run. `delta` is the time against the same checkpoint of the
player's best run, negative when ahead, and `None` until they have finished one.

Cancelling `race_start` keeps the run from starting. A player standing in the start point
starts over once a second, and raises it each time. `race_abort` fires when a run ends at a
respawn; a player who leaves mid-run raises nothing. All four are **gated**.

### Server

| Event | Arguments |
| --- | --- |
| `frame` | `()` |
| `map` | `(map, factory)` |
| `new_game` | `()` |
| `spawn_server` | `()` |
| `chat` | `(player, msg, channel, recipient)` |
| `client_command` | `(player, command)` |
| `server_command` | `(player, command)` |
| `console_print` | `(text)` |
| `set_configstring` | `(index, value)` |
| `cvar_changed` | `(name, old_value, new_value)` |
| `demo_finished` | `(client_id, path, size, discarded, failed)` |
| `demo_flushed` | `(client_id, path, size, failed)` |
| `demo_input_finished` | `(client_id, demo_path, path, size, dropped, failed)` |
| `demo_stream` | `(connected, endpoint, error)` |
| `map_entities` | `(entities)` |
| `workshop_downloaded` | `(item_id, ok, result)` |
| `frame_overrun` | `(late, count)` |
| `unload` | `(plugin)` |

`chat` comes from `G_Say`, so the message arrives exactly as the engine has it and cancelling
stops it being said. Private messages (`/tell`) raise it too, with `recipient` set to the
player who was told and `None` for anything said openly. The channel addresses the speaker, so
a `!command` typed into a tell answers whoever typed it.

`cvar_changed` fires only for a write that changed the live value.

`demo_finished` carries a client id rather than a `Player`, because the player it recorded has
usually left by then. `discarded` means the segment held nothing but a gamestate and was
removed, so there is no file at `path`.

`demo_flushed` answers `flush_demo()`. The first `size` bytes of `path`, the demo's `.part` file,
are a whole demo you can cut. If the demo had closed by then, `path` is `None` and `failed` is
true. See [Cutting demos](Demo-Recording-and-Streaming#cutting-demos).

`map_entities` fires once for every game load, before the game spawns anything. `entities` is
a list of dicts, one for each entity in the map, with keys and values as strings:
`{"classname": "weapon_railgun", "origin": "64 128 24"}`. Change the list in place or return a
new one, and the game spawns from that. The first entry is `worldspawn` and has to stay first.
An entity takes up to 64 keys. No player or entity exists yet, so don't touch either from the
handler. Bots keep the navigation data built for the original layout, so they don't know about
items you add. **Gated**: with nothing hooked the map loads as it always did.

```python
@minqlxtended.hook("map_entities")
def handle_map_entities(self, entities):
    return [e for e in entities if e.get("classname") != "item_quad"]
```

`workshop_downloaded` fires when Steam finishes fetching a workshop item, with `ok` false when
it failed. `result` is Steam's own result code: `1` for success, `9` for an item that doesn't
exist, `2` for a general failure, `3` for no connection to Steam, `16` for a timeout. The
engine restarts its filesystem after a download that worked, so the item is mounted with no
map change.

`frame_overrun` fires at most once a second while server frames are running late. A frame is
late when more than twice the frame length passed since the one before. `late` is the worst
lateness in that second in milliseconds and `count` is how many frames were late. It measures
between frames, so it catches a slow plugin, a slow snapshot and a stalled host alike.
**Gated**: the clock is only read while something is hooked.

### Votes

| Event | Arguments |
| --- | --- |
| `vote_called` | `(player, vote, args)` |
| `vote_started` | `(player, vote, args)` |
| `vote` | `(player, yes)` |
| `vote_ended` | `(votes, vote, args, passed)` |

`vote_called` fires while another vote is already running, and for votes the engine goes on to
reject. Hook `vote_started` for the votes that actually run. `vote` fires whether or not a
vote is running. `vote_ended` also fires for votes abandoned by intermission or a level
change, reported as not passed.

A passing vote's tally is one short: the frame that tips it over the line never records the
deciding vote. An expiry reports the true count.

### What a map change looks like

A map change is not one moment. The order is: `spawn_server`, then the engine tears the old
level down and builds the new one, then `map` and `new_game`.

Everything in between still reaches your handlers. `SV_SpawnServer` drops every bot through
the same path a real disconnect takes, so a `devmap` raises `player_disconnect` for each of
them. It writes ten cvars, so `cvar_changed` fires repeatedly. It prints throughout, so does
`console_print`. It runs the game module's frame export a few times with the entity hooks live.

> **`Plugin.game` is `None` for the whole of that window.** The configstring cache is dropped
> when `spawn_server` fires and `CS_SERVERINFO` is not rewritten until the end.

A handler touching `minqlxtended.level`, an `Entity` or a `GameClient` during that window
raises `EngineStateError` rather than reading freed memory. The game module is genuinely
unmapped for part of it. Hook `map` or `new_game`, which are the first events for which the
new world is complete.