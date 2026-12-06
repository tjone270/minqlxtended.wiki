minqlxtended is configured with cvars, like `qzeroded` itself, so `server.cfg` or `+set` on the
command line both work. Everything has a default except `qlx_owner`.

For plugin cvars see the
[plugins repository](https://github.com/tjone270/minqlxtended-plugins).

### Core

| Cvar | Default | Meaning |
| --- | --- | --- |
| `qlx_owner` | none | The server owner's SteamID64. Without it minqlxtended refuses admin commands unless permissions are pre-set in the database. The owner sits outside the permission system and can run anything, raw Python included |
| `qlx_plugins` | `plugin_manager, essentials, motd, permission, ban, silence, clan, names, log, workshop` | Comma-separated list loaded at launch |
| `qlx_pluginsPath` | `minqlxtended-plugins` | Path to the plugins directory, relative or absolute |
| `qlx_database` | `Redis` | Database driver. Don't change it without reason |
| `qlx_commandPrefix` | `!` | Prefix for chat commands. Several can be given separated by commas, such as `!,.`, and a command answers to any of them |
| `qlx_dropBotsOnRestart` | `1` | Drop bots before the engine restarts itself (an idle restart, or its clock or snapshot counter wrapping). The engine leaves them connected as far as Steam knows, so the server browser lists them twice. `0` leaves them |
| `qlx_version` | set at startup | The running build, read-only and in serverinfo, so a server browser or an A2S_RULES query shows it |
| `qlx_pythonSwitchInterval` | `0.0005` | Seconds a Python thread may hold the GIL before being asked to yield. A background thread holding it stalls the frame for up to this long. `0` leaves CPython's own `0.005`; anything below `0.00005` is treated as `0.00005` |
| `qlx_mapinfoScan` | `1` | Warm the installed-map cache on a background thread at startup. `0` delays the scan until something asks |
| `qlx_workshopPath` | none | Steam Workshop content directory, each item a numeric subdirectory of pk3s. Empty derives it from `fs_basepath` as `../../workshop/content/282440`, where steamcmd usually puts it |

### Database

| Cvar | Default | Meaning |
| --- | --- | --- |
| `qlx_redisAddress` | `127.0.0.1` | Address, or a path if `qlx_redisUnixSocket` is `1` |
| `qlx_redisDatabase` | `0` | Database number |
| `qlx_redisProtocol` | `3` | RESP protocol, `2` or `3` |
| `qlx_redisUnixSocket` | `0` | Treat `qlx_redisAddress` as a UNIX socket path |
| `qlx_redisPassword` | none | Password, if any |
| `qlx_redisTimeout` | `0.5` | Seconds a read or connect may take. A Redis host that stops answering hangs the server for this long, so don't raise it much. `0` waits forever |
| `qlx_permissionCacheTime` | `30` | Seconds a player's permission level is remembered. `!setperm` and any write through the database object evict immediately, so this only affects how fast an edit made outside the server is noticed. `0` disables the cache |

### Logging

| Cvar | Default | Meaning |
| --- | --- | --- |
| `qlx_logs` | `5` | Log files kept. `0` disables retention |
| `qlx_logsSize` | `5000000` | Bytes before a log is rotated. `0` removes the limit |
| `qlx_logLevel` | `DEBUG` | Minimum level reaching `minqlxtended.log`; a name (`DEBUG` to `CRITICAL`) or a number. The console stays at `INFO` regardless. Raise to `INFO` on a busy server, since `DEBUG` writes a record for every line the engine prints |

### Server-side demos

A demo can be recorded per connected client. Segments are written under `fs_homepath` as
`.dm_91`, carrying a `.part` name until finalised. Drive it per client from a plugin with
`start_demo()`, `stop_demo()` and `demo_status()`, and hook [`demo_finished`](Events).
Plugins can also [cut demos](Demo-Recording-and-Streaming#cutting-demos), even while they record.

| Cvar | Default | Meaning |
| --- | --- | --- |
| `sv_demoRecord` | `0` | Record every connected client. `start_demo()`/`stop_demo()` override per client |
| `sv_demoDir` | `demos` | Subdirectory under `fs_homepath` |
| `sv_demoNameFormat` | `%date_slot%slot_%name` | `%date` is `YYYYMMDD-HHMMSS`, `%slot` the two-digit client slot, and `%name` the player's name without colour codes, ASCII punctuation, control characters or invisible marks |
| `sv_demoCleanupParts` | `1` | Delete leftover `.part` files at startup. Anything still `.part` is left over from a crash |
| `sv_demoSkipMapLoad` | `1` | Leave out the empty snapshots a client is sent while it loads a new map, which are timed on the previous map's clock. Server commands sent meanwhile are kept. Applies to streamed points of view too. See [Map loads](Demo-Recording-and-Streaming#map-loads) |

### Remote console

| Cvar | Default | Meaning |
| --- | --- | --- |
| `sv_rconSendTimeout` | `1000` | Milliseconds the server waits to send a line to an rcon client before dropping it. `-1` waits forever, as the engine does by default, so an rcon client that vanishes hangs the server. `0` doesn't wait |

Keep it well above your rcon round trip. The engine throws away the next command from a client it dropped.

### Reliable command guard

Every client has a 64-slot ring of pending reliable commands. Overrun drops clients with
`CL_GetServerCommand: a reliable command was cycled out`. The guard spreads bursts over
several frames and merges consecutive broadcast prints. That covers cosmetic output:
prints, centre-prints, chat and sounds.

Configstring updates are paced per client. Once a client is past the watermark, its updates
are held and released as it catches up, and a newer value for a configstring already held
replaces the held one. Kicking thirty bots at once rewrites the two leader names thirty times
each, and a client that is behind receives each once. Configstrings of 1000 characters or more
and every other command go out untouched.

`qlx_reliable` shows how far behind each client is; `qlx_reliable reset` zeroes the counters.

| Cvar | Default | Meaning |
| --- | --- | --- |
| `qlx_reliableGuard` | `1` | Guard active |
| `qlx_reliableWatermark` | `32` | Backlog depth, of the 64 slots, before pacing starts. Clamped 8 to 56 |
| `qlx_reliableBurst` | `8` | Commands allowed out per frame before pacing starts, and how many are released per frame once it has. Clamped 1 to 32 |

### Team scoreboard trim

The game throws a team scoreboard away entirely once it passes 1023 bytes, dropping everyone
to an eight-column stub. The trim keeps the top of each team intact and degrades the rest:
the highest ranked keep every column, the next group keep their row with stats blanked, the
remainder are left out. Spectators are never trimmed.

Applies to Team Deathmatch, Clan Arena, the CTFs, Freeze Tag, Domination and Attack & Defend.
Free For All and Red Rover are one ranked list: stats are blanked past the full cutoff, and if
that isn't enough the game's stub goes out, which lists more players than a cut-down
scoreboard would.

The engine also throws away any command of 1023 bytes or more without a word, so a scoreboard
that still comes out too long has rows cut from the bottom until it fits. The player asking
always keeps their own row.

At intermission every rank change sends everyone a scoreboard and, in the team gametypes, a
statistics command per row. A few leavers in a row can overrun the reliable ring on a full
server, so a client is sent at most one every `qlx_scoreboardResendMs`.

`qlx_scoreboard` shows what's being held back; `qlx_scoreboard reset` zeroes the counters,
and `qlx_scoreboard verify` prints the widths expected for the players connected.

| Cvar | Default | Meaning |
| --- | --- | --- |
| `qlx_scoreboardTrim` | `1` | Trim active. `0` restores original behaviour |
| `qlx_scoreboardFullPerTeam` | `8` | Players per team keeping full stats. Clamped 0 to 64 |
| `qlx_scoreboardLightPerTeam` | `12` | Players per team appearing at all. Those past `qlx_scoreboardFullPerTeam` keep score, ping and alive state and show zeroes for the rest. Clamped 0 to 64, and raised to `qlx_scoreboardFullPerTeam` if set lower |
| `qlx_scoreboardMinPerTeam` | `3` | How few players per team a scoreboard may be cut to when nothing else fits. Clamped 1 to 64 |
| `qlx_scoreboardBudget` | `1022` | Bytes a scoreboard command may be. Clamped 256 to 1022, the most the engine sends |
| `qlx_scoreboardResendMs` | `500` | Shortest gap between two intermission scoreboards for one client. `0` turns the wait off. Clamped 0 to 10000 |

### Running above 40 fps

The engine treats `sv_fps` as read-only, so `set sv_fps` is refused from `server.cfg`, the command line and rcon. `qlx_fps set <rate>` on the server console or over rcon changes it, and works in a `server.cfg` too. The `sv_fps` plugin sets it from `qlx_svfps` and from `!sv_fps <rate>`, and any plugin can with `minqlxtended.set_cvar("sv_fps", "125", force=True)`.

A frame lasts the whole number of milliseconds in `1000 / sv_fps`, so only 40, 50, 100, 125, 200 and 250 give the rate asked for. `sv_fps 60` runs 16 ms frames, which is 62.5 a second.

Several things assume 25 ms frames, and minqlxtended covers these:

- **The client's copy of `sv_fps`.** The client's game module extrapolates other players and shifts missiles by `1000 / sv_fps`, read from its own cvar, and a stock server never sends the value. minqlxtended puts `sv_fps` in systeminfo, which a client copies into its own cvars on connect and on every change.
- **Antilag.** The game module keeps one position per frame in a ring of `g_lagHaxHistory` entries. The default of 4 reaches back 75 ms at 40 and 24 ms at 125. The ring is grown to cover `g_lagHaxMs` when a map loads, so a change to `sv_fps` takes full effect at the next map.
- **Damage once per frame.** A `trigger_hurt` without its SLOW flag and a `target_laser` hit every frame, so 125 times a second at 125. Both are held to one hit per 25 ms.
- **Snapshot interval.** The engine works each client's interval out when they connect. It is rewritten for everyone connected when `sv_fps` changes.

With `sv_lanForceRate 1`, the default, every client is sent a snapshot each frame. With `0` the engine holds snapshots back to fit each client's `rate`, which at these frame rates is most of them, and a warning is printed when `sv_fps` goes above 40.

**Time nudge.** A client with a negative `cl_timeNudge` (down to -20), or with `cl_autoTimeNudge 1`, which uses minus half its ping, runs its clock that many milliseconds ahead. The client keeps its clock about 5 ms behind the newest snapshot before the nudge, so a nudge past -5 puts it beyond the newest snapshot, where other players are extrapolated from their velocity. That extrapolation stops after one frame, `1000 / sv_fps` ms, and the player is held still until the next snapshot. At 40 the limit is 25 ms and no nudge reaches it. At 80 it is 12 ms and a nudge beyond about -17 does. At 125 it is 8 ms and a nudge beyond about -13 does. A client past the limit sees other players move in steps, which looks like a trail of models behind a fast player. Bringing `cl_timeNudge` closer to 0 on that client removes it: about -10 at 125, about -14 at 80, a little less on a jittery connection.

`qlx_fps` prints the frame length, the real rate, how far antilag reaches, and for each client its rate and how many of its messages were held back. `qlx_fps reset` zeroes the counts.

**How far up it can go.** Nothing in the engine stops at 250: `sv_fps 500` runs 2 ms frames and `1000` runs 1 ms. What limits it is delta compression. The server keeps 32 snapshots for each client and compresses a new one against one the client has acknowledged, as long as that one is under 29 snapshots old. A client whose answer takes longer is sent every snapshot in full, several times the size.

| `sv_fps` | A client must answer within |
| --- | --- |
| 40 | 725 ms |
| 125 | 232 ms |
| 250 | 116 ms |
| 500 | 58 ms |
| 1000 | 29 ms |

The client keeps 32 as well, so the server cannot raise it. A client also draws at most 250 frames a second, so above 250 it receives snapshots it never shows. `qlx_fps` prints the window for the current rate and counts the snapshots each client was sent in full, and a console warning names a client the first time it falls outside. The `sv_fps` plugin stops at 250 unless `qlx_svfpsMax` is raised.

| Cvar | Default | Meaning |
| --- | --- | --- |
| `qlx_lagHaxAuto` | `1` | Grow `g_lagHaxHistory` at map load to cover `g_lagHaxMs` at the current `sv_fps`, and put it back at 40. `0` leaves the cvar alone |
| `qlx_fpsNormaliseDamage` | `1` | Hold `trigger_hurt` and `target_laser` to one hit per 25 ms above 40 fps. `0` lets them hit every frame |
| `qlx_footstepFix` | `1` | Give footsteps back to players whose frames are too short for the game to count. `0` leaves them silent |

Bots take fewer footsteps at 200 and above, and none at 500 and 1000. The game module moves the walk cycle on by 0.4 for each millisecond of a command and rounds down to a whole number, so a command of 1 or 2 ms never moves it and no footstep is raised. A bot sends one command per server frame. Players are unaffected by the server's rate, because their commands are as long as their own frames.

The game works out footsteps from whole milliseconds, so a client above 333 fps, or a bot at
`sv_fps` 500 or 1000, never makes one. With `qlx_footstepFix 1` the server keeps the fraction
the game throws away and sends the step itself, at the pace of a 125 fps client. Other players
hear it. A stock 250 fps client still steps a third slower than a 125 fps one, as it always
has. The fix follows the game's own rules for when a step is made: none with `dmflags 32`,
none for a player holding the Scout rune, and none while walking, crouched or barely moving.

### Client input limits

A client sends one command for every frame it draws, stamped with its own clock, and the engine discards the copies it resends. minqlxtended counts what arrives, so the numbers below are measured from what the client did. A tool that edits the client's memory passes the pure check and can pass VAC, and still shows up here.

- **Frame rate.** The stock client stops at `com_maxfps 250`. Measured from a stock client that is 248 commands a second, with no second over 266. A client patched to run faster sends more, and so does a stock one given `com_maxfps 250x`, which the client's limiter misreads as no limit (700 to 880 commands a second when tried). Past 333 frames a second every command is 2 ms or shorter, and for the reason given under [Running above 40 fps](#running-above-40-fps) that player makes no footsteps, for themselves or anyone else.
- **Clock.** The client's clock against the server's over ten-second windows. A stock client holds between 0.99 and 1.01. This limit has not been tried against a real speed hack.
- **Field of view.** Every command carries it, and the stock client holds it to 130 in code.

| Cvar | Default | Meaning |
| --- | --- | --- |
| `qlx_maxClientFps` | `250` | Commands a second a client may send. 10% is allowed on top, and it has to be over for three seconds running. `0` for no limit |
| `qlx_maxClientTimeRatio` | `1.05` | How fast a client's clock may run against the server's, for three windows running. `0` for no limit |
| `qlx_maxClientFov` | `130` | The widest field of view a client may send. `0` for no limit |
| `qlx_maxClientStalls` | `0` | Stalls a minute a client may have. `0` for no limit, which is the default |
| `qlx_aimStats` | `1` | Keep the aim figures described below. `0` turns them off |

Going over a limit prints one console line and raises the [`input_anomaly`](Events#players) event. The core does nothing to the player. What happens next is a plugin's choice: `anomalies` ignores it unless `qlx_inputAnomalyAction` is set to `log`, `warn`, `kick` or `ban` (default `off`). Any of those logs it and records it against the player's SteamID. `ban` lasts `qlx_inputAnomalyBanDays` (default `7`) and needs the `ban` plugin loaded to keep the player out. `qlx_inputAnomalyRecord` (default `1`) also starts a results recording of the player. Bots are counted and never judged.

`qlx_input` prints each client's numbers, and `Player.input_stats` gives a plugin the same.

**Stalls.** A stall is a quarter of a second or more with nothing from a client that was
playing, unless the server itself was late. A lag switch looks like that, and so does a bad
connection, so `qlx_maxClientStalls` is off until you know what your players' links normally
do. `input_stats` has `stalls`, `stall_longest` (ms), `stalls_minute` and `burst_peak`, the
most commands that arrived in one server frame. Going over the limit raises `input_anomaly`
with the kind `"lag"`.

**Odd values.** `odd_moves` counts commands whose movement values a keyboard can't send, and
`odd_buttons` counts button bits the game doesn't define. A keyboard player sends a handful of
odd movement values in thousands of commands, and a controller or a bot sends them all the
time. There is no limit on either.

**Aim.** For every machinegun, shotgun, lightning gun, railgun, chaingun and heavy machinegun
shot the server notes how far the crosshair was from the nearest target, how far the view
turned in the 100 ms before, and how fast its quickest step was. `Player.aim_stats` gives them
per weapon with hits and misses apart, and `qlx_input` prints them. They are the measures
`tools/ucmd_aim.py` takes from a recording. There is no limit and no event: a good player
flicks and tracks too, so read them next to a demo.

**Double pickups above 250 fps.** A client running far over the stock frame rate predicts
each item pickup twice: the sound plays twice and the HUD names two items, though the server
gave one. `anomalies` holds `cg_predictItems` at `0` on a client it has seen over 300 commands
a second for four seconds, tells the player once, and puts their own value back after ten
seconds under. If the player changes it back while still over, it is held again.
`qlx_inputFixPickups 0` turns this off. The server sets the cvar through systeminfo, sent to
that one client.

What the server cannot see: a wallhack changes nothing the client sends. An aimbot can only be judged from many shots by a person. For that, record the player with results (`sv_demoRecord 3`, or `!watch <id>` from `anomalies`) and read the `.ucmd_91` with `tools/ucmd_aim.py`, which prints how far off centre each hitscan shot was and how sharply the view turned into it.

### Steam query limit

Steam answers a server query (A2S_INFO, A2S_PLAYER, A2S_RULES) with a reply several times its
size, so forged queries can bounce traffic off the server at someone else. These limits drop
queries over a per-address rate and a server-wide one. Other packets aren't touched.

A flood of forged queries can use up the server-wide limit, and the server may drop out of the
browser until it stops.

| Cvar | Default | Meaning |
| --- | --- | --- |
| `qlx_steamQueryRate` | `1` | Queries per second from one address. `0` turns the per-address limit off |
| `qlx_steamQueryBurst` | `10` | Queries one address can send at once. `0` also turns the per-address limit off |
| `qlx_steamQueryGlobalRate` | `10` | Queries per second from all addresses together. `0` turns it off |
| `qlx_steamQueryRulesRate` | `1` | A2S_RULES queries per second from one address |
| `qlx_steamQueryRulesBurst` | `10` | A2S_RULES queries one address can send at once |
| `qlx_steamQueryRulesGlobalRate` | `10` | A2S_RULES queries per second from all addresses together |
| `qlx_steamQueryDropRules` | `0` | `1` answers no A2S_RULES query at all |

A2S_RULES has the largest reply of the three, every serverinfo cvar, so it has to pass its own
limits as well as the general ones. Server browsers use it for the rules pane only.

Changes take up to five seconds to apply.
