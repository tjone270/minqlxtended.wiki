minqlxtended can write a separate demo for every player on the server, and it can send those same demos to a relay over the network while the match is still running. Both features read the same data and are configured separately, so you can run either one on its own or both at once.

Everything here is server-side. Players need no client changes and are not told a demo is being recorded. A live stream does advertise itself, as described under [Telling players](#telling-players).

Contents
========
- [How the two features relate](#how-the-two-features-relate)
- [Server-side demo recording](#server-side-demo-recording)
- [Live demo streaming](#live-demo-streaming)
- [The reference relay](#the-reference-relay)
- [The wire protocol](#the-wire-protocol)
- [Troubleshooting](#troubleshooting)

How the two features relate
===========================
Quake Live sends each connected client its own stream of snapshots. A `.dm_91` demo is that stream written to a file with a small amount of framing. minqlxtended taps the engine where those messages leave the server, so it can copy each one to a file, to a network relay, or to both.

The two consumers are independent:

- **Recording** is controlled by `sv_demoRecord` and writes `.dm_91` files under `fs_homepath`.
- **Streaming** is controlled by `sv_demoStream` and sends the same blocks to a relay over TCP.

Streaming works with `sv_demoRecord 0`, and recording works with `sv_demoStream 0`. The message is copied once and offered to whichever consumer wants it, so running both costs little more than running one.

Both features are present in `nopy` builds. Neither needs the embedded Python interpreter, though the per-player controls and events described below do.

One demo, or one point of view, covers one client for one map. A map change finalises what is open and starts again, because each client is sent a fresh gamestate at that point and a `.dm_91` has to begin at one.

Server-side demo recording
==========================

Quick start
-----------
```
set sv_demoRecord 1
set sv_demoDir demos
```
Demos then appear under `<fs_homepath>/demos/`, one per player per map.

Cvars
-----
| Cvar | Default | Meaning |
|---|---|---|
| `sv_demoRecord` | `0` | `1` records every connected client. `2` also writes each one a `.ucmd_91` with every command the server ran for them, and `3` adds what each command did. See [Input Recording](Input-Recording). `0` records nobody, apart from players a plugin asks for explicitly. |
| `sv_demoDir` | `demos` | Output directory, relative to `fs_homepath`. Created if missing, including intermediate directories. |
| `sv_demoNameFormat` | `%date_slot%slot_%name` | Filename template. See [Filenames](#filenames). |
| `sv_demoCleanupParts` | `1` | At startup, delete leftover `.part` files under the output directory, skipping any modified in the last sixty seconds. Only consulted once per process. |
| `sv_demoSkipMapLoad` | `1` | Leave out what a client is sent while it loads a new map. See [Map loads](#map-loads). Applies to streamed points of view too. |

All five are `CVAR_ARCHIVE`, so they can go in `server.cfg` or on the command line with `+set`.

Filenames
---------
The finished path is `<fs_homepath>/<sv_demoDir>/<name>.dm_91`, where `<name>` comes from `sv_demoNameFormat`. Three tokens are substituted:

| Token | Expands to |
|---|---|
| `%date` | Local time when the demo opened, as `YYYYMMDD-HHMMSS` |
| `%slot` | Client slot, always two digits |
| `%name` | The player's name at the moment the demo opened |

Any other `%` is copied through as written. In the player name, colour codes are removed and spaces become underscores. ASCII letters, digits, `-` and `_` are kept, as is anything outside ASCII except control characters and invisible or right-to-left marks. A name left empty becomes `x`.

The default template produces names like `20260912-213145_slot03_Thomas.dm_91`.

The `.part` file
----------------
A demo is written to `<name>.dm_91.part` and renamed to `<name>.dm_91` once it closes cleanly. The `.part` suffix goes on the end of the whole final name, so both extensions are present while recording.

A `.part` file left on disk means that demo never finished. The usual cause is the server being killed outright or crashing with the file open, since a normal shutdown, `quit` and `killserver` included, finalises open demos first. It can also happen on a healthy server: a write error, a failure to close the file or a failed rename all leave the `.part` in place and report the demo as failed. So does a shutdown where the writer takes longer than two seconds to drain.

Leaving `sv_demoCleanupParts` at `1` sweeps those away when the server next starts. The sweep descends up to eight levels below the output directory, because `sv_demoNameFormat` may contain a `/`, and it skips anything modified in the last sixty seconds so that a `.part` belonging to another server sharing the directory is left alone. Set it to `0` if you would rather keep them all for inspection.

A demo that contains only a gamestate and no gameplay is deleted when it closes, so a player who connects and immediately leaves does not litter the directory.

Map loads
---------
After a map change the server keeps sending each player snapshots while their client loads the new map. Those snapshots are empty, and until the client confirms it has the new gamestate they are timed on the previous map's clock. A demo that kept them would jump backwards a few seconds in, by however long the previous map ran, and some demo players then show a negative duration.

With `sv_demoSkipMapLoad` at `1`, a demo keeps the gamestate and leaves out everything up to the first full snapshot on the new map's clock. Server commands sent during the load, such as chat and configstring updates, are written into the demo just before that snapshot, so the demo still has them. The same applies to a streamed point of view.

A player on a slow connection can still be acknowledging one of the left-out snapshots just after the demo resumes, and the server would then send them changes against it that the demo cannot decode. minqlxtended sends that player full snapshots until they acknowledge one the demo kept, which takes about one round trip.

Players who join mid-map are never sent the previous map's clock, so their demos are unaffected. Set the cvar to `0` to record the load as the engine sends it.

Per-player control from Python
------------------------------
Recording can be turned on and off for one player, overriding `sv_demoRecord` in either direction. The override lasts until that player disconnects.

```python
player.record_demo()   # record this player, whatever sv_demoRecord says
player.stop_demo()     # finalise and stop, whatever sv_demoRecord says
player.demo_status     # DemoStatus(recording, requested, path)
```

`DemoStatus` carries three fields:

| Field | Meaning |
|---|---|
| `recording` | Whether a demo is being written for this player right now |
| `requested` | `1` explicitly recorded, `-1` explicitly excluded, `0` following `sv_demoRecord` |
| `path` | Final path of the demo being written, or `None` |

While a demo is open the bytes are in `path + ".part"`. The size only becomes known when the demo closes.

`record_demo()` returns `True` if a demo is already being written and `False` if the request is only queued. A demo has to begin at a gamestate, so a player already in the game starts recording at their next one, usually the next map or their next spawn into a fresh gamestate.

These three read engine memory directly and must run on the game thread. Call them from a hook, or marshal with `@minqlxtended.next_frame`.

The module-level equivalents are `minqlxtended.start_demo(client_id)`, `stop_demo(client_id)` and `demo_status(client_id)`.

The `demo_finished` event
------------------------
Fires once the writer has finished with a demo.

```python
@minqlxtended.hook("demo_finished")
def handle(client_id, path, size, discarded, failed):
    if failed:
        minqlxtended.get_logger().warning("demo for slot %d failed: %s", client_id, path)
    elif not discarded:
        upload(path, size)
```

| Parameter | Meaning |
|---|---|
| `client_id` | Slot the demo was recorded from |
| `path` | Where the demo ended up |
| `size` | Size in bytes |
| `discarded` | The demo held only a gamestate and was deleted, so nothing exists at `path` |
| `failed` | The writer hit an error. `path` is then the `.part` file left behind, already carrying the suffix |

Check `discarded` and `failed` before touching the file. On failure `path` is the `.part` path as it stands on disk, so use it as given rather than appending anything.

The event fires even when no file was ever created, for instance when the path came out too long or the file could not be opened. In that case `failed` is true and `size` is `0`. Completions are queued for the game thread, and a queue overflow counts the loss rather than reporting it, so treat the event as reliable in practice but not as an accounting guarantee.

Like every other event this runs on the game thread, so do the slow part in a worker.

Cutting demos
-------------
A plugin can cut part of a demo into a new file. That's how you get one demo per match on a server that stays on one map: `map_restart` sends no gamestate, so a player's demo runs straight through every match.

```python
scan = minqlxtended.demo_scan(path)                      # a DemoScan
minqlxtended.demo_cut(path, out_path, start_ms, end_ms)
scan, rows = minqlxtended.demo_index(path)               # a row per snapshot
```

Times are server times in milliseconds, as `demo_scan()` reports them for the same file.

To mark a moment in a player's demo, note `player.connection.netchan.outgoing_sequence`. Pass it to `demo_scan()` as `arm_seq` to get that moment's time back as `arm_ms`, and the time the match went live after it as `live_ms`. Pass it to `demo_cut()` as `start_seq` so the cut can't start earlier.

To cut a demo that's still recording, call `player.flush_demo()`. `demo_flushed` then gives you the `.part` path and how many bytes of it are whole; pass that as `max_bytes`. If the demo has closed by the time you cut, the finished file is read instead.

A minimal plugin that cuts each match out of its players' demos:

```python
import minqlxtended

class match_cuts(minqlxtended.Plugin):
    def __init__(self):
        super().__init__()
        self.marks = {}

    @minqlxtended.hook("game_countdown")
    def mark(self):
        self.marks = {p.id: p.connection.netchan.outgoing_sequence for p in self.players()
                      if p.team != "spectator" and p.demo_status.recording}

    @minqlxtended.hook("game_end")
    def flush(self, aborted):
        for client_id in self.marks:
            minqlxtended.flush_demo(client_id)

    @minqlxtended.hook("demo_flushed")
    def flushed(self, client_id, path, size, failed):
        arm_seq = self.marks.pop(client_id, None)
        if arm_seq is not None and not failed:
            self.cut(path, size, arm_seq)

    @minqlxtended.thread
    def cut(self, path, size, arm_seq):
        scan = minqlxtended.demo_scan(path, arm_seq, size)
        if scan.gamestate_count == 1 and scan.clock_resets_since_arm == 0:
            out = path.removesuffix(".dm_91.part") + "_match.dm_91"
            minqlxtended.demo_cut(path, out, scan.arm_ms, scan.last_ms, arm_seq, size)
```

A player who leaves mid-match gets `demo_finished` instead. Cut theirs the same way, without `max_bytes`.

For real use, load `match_demos` from [minqlxtended-plugins](https://github.com/tjone270/minqlxtended-plugins). It also handles joins, leaves, map changes and restarts, cuts every player's demo to the same window, and writes snapshot indexes.

Before cutting, check that `gamestate_count` is `1`, since only a file's first gamestate can be cut, and that `clock_resets_since_arm` is `0`, since a cut across a backwards clock jump won't play back. Demos recorded with `sv_demoSkipMapLoad 1` pass both.

`demo_scan()`, `demo_cut()` and `demo_index()` run on any thread and release the GIL. They raise `OSError` when a file can't be read or written, and a failed cut removes its output. `flush_demo()` must run on the game thread.

`demo_index()` returns the `DemoScan` and one `(offset, time, length, delta)` row per snapshot. `offset` is the start of the message's 8-byte header and `length` the bytes after it. A `delta` of `0` is a full snapshot, the only kind a player can seek to.

Live demo streaming
===================
Streaming sends the same per-player blocks to a relay over one TCP connection. The relay can write them to `.dm_91` files as they arrive, or feed a client that shows the point of view live. Because the server does the copying, a viewer watching through a relay occupies no server slot and is invisible to the players.

Quick start
-----------
Start the reference relay somewhere it can be reached:
```
python3 tools/demo_stream_relay.py --host 0.0.0.0 --port 27999 --out ./povs
```
Then point the server at it:
```
set sv_demoStream 1
set sv_demoStreamHost 10.0.0.5
set sv_demoStreamPort 27999
```
Check the link with `qlx_stream` on the server console.

Streaming needs both `sv_demoStream 1` and a host. Setting one without the other does nothing.

Cvars
-----
| Cvar | Default | Meaning |
|---|---|---|
| `sv_demoStream` | `0` | `1` enables streaming, given a host. |
| `sv_demoStreamHost` | empty | Relay hostname or address. Empty disables streaming. |
| `sv_demoStreamPort` | `27999` | Relay port. |
| `sv_demoStreamToken` | empty | Shared secret sent in the handshake. Empty sends none. |
| `sv_demoStreamTokenFile` | empty | Read the token from this file instead. Used in preference to the cvar whenever the file yields something; an unreadable or empty file falls back to `sv_demoStreamToken`. |
| `sv_demoStreamSlots` | empty | Comma-separated client slots to stream. Empty streams every slot. |
| `sv_demoStreamHeartbeat` | `5000` | Milliseconds between heartbeats. Clamped to 1000-60000. |
| `sv_demoStreamTimeout` | `5000` | Milliseconds to wait for the connection to open and then for the handshake reply. Clamped to 500-60000. |
| `sv_demoStreamStall` | `2000` | Milliseconds since the last successful send before the link counts as stalled. Clamped to 200-60000. |
| `sv_demoStreamDrop` | `10000` | Milliseconds since the last successful send before the link is closed. Measured from the same instant as the stall timer, so it is not added to it. Clamped to 1000-300000. |
| `sv_demoStreamMaxLag` | `2000` | Milliseconds the stream may fall behind before blocks are dropped. `0` disables the limit. Otherwise clamped to 100-60000. |
| `sv_demoStreamResync` | `1` | Force a full snapshot to repair a point of view that lost blocks. |
| `sv_demoStreamResyncPerFrame` | `1` | How many clients may be forced a full snapshot in one frame. Clamped to 1-64. |
| `sv_demoStreaming` | `0` | Read-only, and sent to clients. See [Telling players](#telling-players). |
| `sv_demoStreamKeyframeSec` | `0` | Seconds between forced full snapshots for each streamed player, so a relay can start a viewer straight away. `0` turns it off; otherwise clamped to 2-60. Each one briefly pauses that player and counts against `sv_demoStreamResyncPerFrame`. Needs `sv_demoStreamResync 1`. |

Choosing which players to stream
--------------------------------
`sv_demoStreamSlots` takes a list of client slots, so `set sv_demoStreamSlots "0,1,2,3"` streams the first four. Slots outside `0`-`63` are ignored, and an unparseable entry stops the list there. An empty value streams everyone.

A plugin can override the list for one player:
```python
player.start_stream()    # stream this player, whatever the cvars say
player.stop_stream()     # stop and close their point of view
player.stream_status     # StreamSlot for this player, or None
```
The override lasts until that player disconnects. `start_stream()` returns `True` if blocks are already going out and `False` if the request is queued for their next gamestate. It still needs a relay host configured.

The module-level equivalents are `minqlxtended.start_stream(client_id)`, `stop_stream(client_id)` and `stream_status()`.

`qlx_stream`
------------
The console command reports the link and the per-slot state.

```
qlx_stream              show the report
qlx_stream reset        clear the counters
qlx_stream reconnect    drop the link and dial again, re-reading the token file
qlx_stream resync       force a full snapshot on every open point of view
```

`qlx_stream resync` only marks the points of view as needing one. The snapshots are forced on later frames, and nothing happens at all while `sv_demoStreamResync` is `0`.

A report looks like this:
```
Demo stream: on, endpoint 10.0.0.5:27999, link up.
Token a1b2c3d4. 18442 frames, 3921044 bytes sent. Ring 0 now, 65536 deepest, 12ms behind.
Dropped: 0 ring full, 0 link down, 0 relay stalled, 0 too far behind. 0 gaps, 0 resyncs, 1 reconnects.
slot  open  desync  resync  gen  name
   0     1       0       0    2  Thomas
   3     1       0       0    1  ^1Someone
```

The first line is configuration and link state. The second is throughput and how far behind live the stream is. The third counts what was lost and why. Only slots with an open or desynced point of view are listed.

`stream_status()` returns the same information to Python as a `StreamStatus`, with a `slots` tuple of `StreamSlot` entries. Both are snapshots taken when you ask, and both read game-thread state, so marshal with `@minqlxtended.next_frame`.

How loss is handled
-------------------
A live point of view can survive losing blocks, because the next full snapshot gives the viewer a complete picture again. A `.dm_91` on disk cannot, which is why the two features behave differently under pressure: the recorder closes the file, and the stream declares a gap and carries on.

Blocks are dropped for four reasons, each counted separately in the report:

- **Ring full.** The queue between the game and the sending thread filled up. The queue holds 16MB.
- **Link down.** There is no connection at the moment.
- **Relay stalled.** The relay has not read anything for longer than `sv_demoStreamStall`. Should it stay that way until `sv_demoStreamDrop`, the link is closed and further losses count as link down instead.
- **Too far behind.** The stream is further behind live than `sv_demoStreamMaxLag`.

Both stall timers measure the same thing, the time since the last successful send, so they are thresholds on one interval rather than two waits in sequence. With the defaults the link is considered stalled at two seconds and dropped at ten, not at twelve.

Every gap is reported to the relay, so a viewer is told the point of view is incomplete rather than being shown corrupt data. With `sv_demoStreamResync 1` the server then forces that client a full snapshot, which re-establishes the point of view within a frame or two. That costs the affected player one fragmented message and a brief pause, so `sv_demoStreamResyncPerFrame` limits how many clients can be made to do it at once. Leave it at `1` unless you have measured that a higher value is safe.

The last reason deserves a note. A relay that reads slowly but never quite stops will not trip the stall timer, so without a lag limit the queue simply grows until it holds about eighty seconds of match. `sv_demoStreamMaxLag` is what stops that, by dropping blocks once the stream falls too far behind and resuming once it has caught up to half the limit.

Reconnecting mid-match
----------------------
The sending thread keeps the newest gamestate for every open point of view and replays it when a connection is established. Without that, a relay that connects part-way through a map would receive snapshots that refer to a gamestate it never saw, and would have to wait for the next map to show anything.

The current configstrings are sent alongside, as `SF_CONFIGSTRINGS` frames. They are metadata for the relay rather than part of the demo, because a replayed gamestate still carries the values it had when the client first connected. Showing a viewer current scores and names means turning those frames into `cs` commands spliced into the stream, which is work for whatever consumes it. The reference relay logs that it cannot do this yet.

A dropped link is retried automatically, backing off from one second to a maximum of thirty.

Telling players
---------------
`sv_demoStreaming` is read-only and goes out in the serverinfo, so a connecting client can tell that the server streams. It carries no host, port or token. Deliberately advertising this is the honest default for a feature that lets somebody watch any point of view live.

The `demo_stream` event
-----------------------
Fires once for each transition of the link, and only when streaming is configured.

```python
@minqlxtended.hook("demo_stream")
def handle(connected, endpoint, error):
    if connected:
        minqlxtended.get_logger().info("demo stream up to %s", endpoint)
    else:
        minqlxtended.get_logger().warning("demo stream down: %s", error)
```

| Parameter | Meaning |
|---|---|
| `connected` | `True` when the handshake completed, `False` when the link dropped |
| `endpoint` | The relay, as `host:port` |
| `error` | Why it dropped, or an empty string when it came up |

A link that flaps between two frames reports only where it ended up, so you will not be woken twice for one blip.

Security
--------
- **The token never reaches clients.** `sv_demoStreamToken` is deliberately not `CVAR_SERVERINFO` or `CVAR_SYSTEMINFO`. Only a hash of it appears in `qlx_stream` output and in `StreamStatus.fingerprint`.
- **Prefer the token file.** `sv_demoStreamTokenFile` keeps the secret out of `server.cfg`, out of a cvar dump and out of an rcon `cvarlist`. The file is re-read when its path changes and when you run `qlx_stream reconnect`.
- **The relay cannot steer the server.** The server accepts only two frames from the relay, both fixed-length. Anything else drops the connection.
- **Streaming every point of view live is a wallhack.** Whatever consumes the stream is responsible for a broadcast delay and for deciding who may watch. The reference relay does neither.

The reference relay
===================
`tools/demo_stream_relay.py` implements the relay side. It exists as a working description of the protocol and as a way to test the server, so treat it as a test harness rather than something to expose publicly.

Running it
----------
```
python3 tools/demo_stream_relay.py [--host H] [--port P] [--out DIR] [--token T] [--slow N]
```

| Option | Default | Meaning |
|---|---|---|
| `--host` | `127.0.0.1` | Address to listen on. Use `0.0.0.0` to accept from other machines. |
| `--port` | `27999` | Port to listen on. |
| `--out` | `povs` | Directory for the `.dm_91` files. |
| `--token` | none | Require this token in the handshake. |
| `--slow` | `0` | Read at this many bytes a second, to exercise `sv_demoStreamMaxLag`. |

It needs only a Python 3 interpreter and takes any number of servers at once, one thread each.

Output layout
-------------
Each server gets its own directory under `--out`, named from its `sv_steamAccount`. The same name prefixes that server's log lines, so several servers stay legible in one terminal.

```
povs/
  90000000000000001/
    20260912-213145_slot00_Thomas_g1_mabc12345.dm_91
    20260912-213145_slot03_Someone_g1_mabc12345.dm_91
```

The filename carries the time the point of view opened, the slot, the player name, a generation counter and the match GUID prefixed with `m` and cut to eight characters. A point of view covers one client for one map, so one file can span several matches on the same map, and the GUID in the name is whichever match was running when it opened.

A server that sends no Steam account falls back to a directory named from its address and source port. The source port changes on every reconnect, so such a server scatters its points of view across a new directory each time it connects. Set `sv_steamAccount` if you care about that.

Each file stays valid while it grows. After every block the relay writes the end-of-demo marker and seeks back over it, so the file can be opened at any moment without waiting for the point of view to close. A point of view that closes having received only a gamestate is deleted.

Limitations
-----------
- No broadcast delay, no viewer handling and no authentication beyond the shared token.
- A point of view replayed after a reconnect has stale scores and names. Fixing that means synthesising `cs` commands from the configstrings the relay is sent, which needs a Huffman bit writer the relay does not have yet. It logs when this happens.

The wire protocol
=================
Read this if you are writing your own relay. Everything is little-endian.

Frame header
------------
Every frame starts with eight bytes:

```
+0  u8   type
+1  u8   flags
+2  u16  slot      (0xFFFF when the frame is not about one client)
+4  u32  payload length
```

Handshake
---------
The server connects and sends `SF_HELLO` (`0x01`) with a 168-byte payload:

```
+0    u32  magic      0x56544C51
+4    u32  protocol   1
+8    u64  session
+16   u64  steam_id   sv_steamAccount, or 0
+24   u32  max_clients
+28   u32  sv_fps
+32   token[64]
+96   reserved[32]
+128  build[40]       minqlxtended version
```

Reject anything whose magic or protocol does not match. Identify a server by `steam_id`, falling back to the peer address when it is `0`.

Reply with `SF_HELLO_ACK` (`0x02`) and an 8-byte payload:

```
+0  u32  protocol   must equal 1
+4  u32  status     0 accepted, 1 token rejected, anything else refused
```

The server closes the link if the payload is shorter than 8 bytes or the protocol does not match, so an empty acknowledgement will not do. A status of `1` also tells the server to back off to the full thirty seconds before trying again, since a relay that refuses a token will keep refusing it. The server gives up waiting after `sv_demoStreamTimeout` and retries.

Frames from the server
----------------------
| Type | Name | Carries |
|---|---|---|
| `0x03` | `SF_HEARTBEAT` | `u32` thread uptime in ms, then `u32` bytes still queued on the server. |
| `0x10` | `SF_SLOT_OPEN` | A point of view begins. |
| `0x11` | `SF_BLOCK` | One demo block. |
| `0x12` | `SF_SLOT_CLOSE` | A point of view ends. The reason is in the payload. |
| `0x13` | `SF_GAP` | Blocks were lost for this slot. |
| `0x20` | `SF_CONFIGSTRINGS` | Configstrings, as index and text pairs. |
| `0x21` | `SF_SERVER_INFO` | Configstring 0, with the server id. |

The only frames the server accepts back are `SF_HELLO_ACK` and `SF_HEARTBEAT`, and neither may carry more than 64 bytes of payload. Sending anything else, or anything larger, drops the connection.

Echoing heartbeats is what the reference relay does, and it is the simplest way to show the link is alive. The server does not require it: stalls are detected from its own send progress, not from anything the relay says.

Payload layouts
---------------
`SF_SLOT_OPEN`:
```
+0   u32  gen              generation, bumped each time the slot reopens
+4   u32  gamestate_seq
+8   u64  steam_id         the player
+16  u32  flags            0x01 live, 0x02 replayed after a reconnect
+20  u32  command_seq
+24  u32  gs_command_seq
+28  u32  reserved
+32  name[40]              colour codes intact
```

`SF_BLOCK`:
```
+0  u32  seq
+4  u32  gen
+8  body[length - 8]
```
Frame flags are `0x01` when the block is the gamestate that opened the point of view and `0x02` when it is a full, non-delta snapshot. The body is exactly a `.dm_91` block body, so a relay writing files needs no re-encoding: write `seq`, then the body length, then the body.

`SF_GAP`:
```
+0   u32  gen
+4   u32  first_seq
+8   u32  dropped
+12  u32  reason     0 ring full, 1 relay stalled, 2 link down, 3 too far behind
```

`SF_SLOT_CLOSE`:
```
+0  u32  gen
+4  u32  reason     0 disconnect, 1 map change, 2 shutdown, 3 new gamestate, 4 streaming off
```

`SF_SERVER_INFO`:
```
+0  u32  server_id
+4  u32  text_len
+8  text[text_len]
```

`SF_CONFIGSTRINGS`:
```
+0  u32  server_id
+4  u32  count
then count times:  u16 index, u16 len, char[len]
```
Frame flag `0x01` means this begins a fresh set and `0x02` means it is the last chunk of one. A frame without `0x01` patches the set you already hold, which is how a changed match GUID arrives mid-map.

Troubleshooting
===============
**`qlx_stream` says the link is down and the error mentions the address.** The relay is not listening, or a firewall is in the way. Check that the relay was started with `--host 0.0.0.0` if it is on another machine.

**The link comes up and immediately drops.** Usually a token mismatch. Compare `sv_demoStreamToken` against the relay's `--token`, and remember that `sv_demoStreamTokenFile` wins when both are set.

**`Dropped: ... too far behind` keeps climbing.** The relay cannot keep up, or the path to it is too slow. Raise `sv_demoStreamMaxLag` if the lag is tolerable for your viewers, or find out why the relay is slow. Watch the `deepest` figure in the report to see how bad it gets.

**Lots of resyncs.** Something is repeatedly losing blocks. Fix the cause rather than raising `sv_demoStreamResyncPerFrame`, because each forced snapshot costs a real player a pause.

**No demos appear on disk.** Check `sv_demoRecord` is `1` and that `fs_homepath` is writable. Demos land under `fs_homepath`, which is not always where you started the server from.

**A demo is missing but a `.dm_91.part` is there.** That demo was never finalised, so it is unlikely to be playable. Either the server died with the file open, or the writer hit an error, in which case `demo_finished` fired with `failed` set and the reason is in the log.

**Recording or streaming will not start for a player already in the game.** Both have to begin at a gamestate. The request is remembered and takes effect at the player's next one.

See also
========
- [Configuration](https://github.com/tjone270/minqlxtended/wiki/Configuration) for every cvar minqlxtended adds.
- [Events](https://github.com/tjone270/minqlxtended/wiki/Events) for `demo_finished`, `demo_stream` and the rest.
- [Writing Plugins](https://github.com/tjone270/minqlxtended/wiki/Writing-Plugins) for `@minqlxtended.next_frame` and the game-thread rules.