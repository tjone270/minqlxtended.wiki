A server-side demo segment can have a second file beside it: a `.ucmd_91` holding every usercmd
the server ran for that client, in the order it ran them, with the packet each one arrived in. A
`.dm_91` only carries what the server sent. The commands travel the other way and are in no demo,
so a demo shows the result of the last command before each snapshot and nothing of the ones in
between. The `.ucmd_91` has all of them.

A file with results also has what each command did: where it left the player, why a command
didn't move them, and every shot, trace and hit it produced. See [Results](#results).

This page is the whole format. Everything a decoder needs is here.

Turning it on
-------------

| Cvar | Default | |
|---|---|---|
| `sv_demoRecord` | `0` | `0`: off. `1`: record a demo of every connected client. `2`: and a `.ucmd_91` of their commands beside each demo. `3`: the commands and their results. |

A plugin can record a player whatever `sv_demoRecord` says, and choose that player's `.ucmd_91`:

```python
player.record_demo(ucmd=minqlxtended.DemoInput.RESULTS)
```

`DemoInput.NONE`, `COMMANDS` and `RESULTS` are 0, 1 and 2. Without `ucmd`, or with None, the player's `.ucmd_91` follows `sv_demoRecord`, so a player recorded on
request while it is `0` or `1` gets none. The level lasts until the player disconnects or
`record_demo` is called for them again.

The level is read when a segment opens, so a change takes effect at the client's next gamestate.
A change that leaves a recorded player with no `.ucmd_91` is the exception: capture stops at their
next command, and the file stays open until its demo ends, with an END record that says it was
stopped.

`sv_demoRecord` is in serverinfo, so the gamestate at the start of every `.dm_91` shows what it
was set to when the segment began, and a later change reaches the demo as a configstring update.
Players and server browsers see it as well. It shows how the server was set, which isn't always
what a segment got: a player recorded on request can have a demo and a `.ucmd_91` while it is `0`,
`3` records commands only when results aren't available, and a file can fail. The flags in the
`.ucmd_91` header say what the file holds.

Results need hooks on qagame's syscall table. If those couldn't be put in place when the map
loaded, the server prints a warning, and a level that asks for results records commands only.

Files
-----

The name is the demo's name with `.ucmd_91` in place of `.dm_91`:

```
demos/20261205-201500_slot03_tenbit.dm_91
demos/20261205-201500_slot03_tenbit.ucmd_91
```

The file is written as `<name>.ucmd_91.part` and renamed into place when its demo ends, just before
the `.dm_91` is. A segment that only got as far as its gamestate is thrown away, and its `.ucmd_91`
goes with it. On a write error the `.part` stays on disk and the event says it failed. The demo
carries on recording without it. `sv_demoCleanupParts` removes old `.ucmd_91.part` files at startup
with the rest.

Event
-----

```python
@minqlxtended.hook("demo_input_finished")
def handle(self, client_id, demo_path, path, size, dropped, failed):
    ...
```

It fires straight after `demo_finished` for the same segment, so a plugin that waits for both can
count on that order. `demo_path` is the segment's path as `demo_finished` had it. `size` is the
file's length in bytes. `dropped` counts commands that ran but never reached the file (see
[Drops](#drops)). `failed` is True if the file could not be opened, written or renamed, and `path`
is then the `.part` name. It does not fire for a discarded segment.

Which commands are in the file
------------------------------

The capture point is qagame's `ClientThink`, entered through the game module's export table
(qzeroded.x64 build 1069). Every command the server runs for a client goes through it exactly once:

1. `SV_UserMove` (`0x43a740`) reads up to 32 commands from a `clc_move`. A client resends its last
   few commands in every packet in case one is lost. For a client in the game, the server only runs
   a command whose `serverTime` is later than the last one it ran (`lastUsercmd.serverTime`) and no
   later than the last in the packet. The resent copies fail the first test and go no further.
2. `SV_ClientThink` (`0x43a6e0`) stores the command as `lastUsercmd`, and if the client is
   `CS_ACTIVE`, jumps to `ClientThink` with the slot number. That jump is the only caller of this
   export.
3. We take the command from `lastUsercmd` there, before qagame sees it.

So the file holds each command once, de-duplicated, in execution order. Two commands are run by
other routes and are not in it:

- The first command after a gamestate goes to `ClientBegin` through `SV_ClientEnterWorld`.
- `ClientSpawn` runs the last command again directly when a player spawns.

Format
------

Little-endian throughout. Two variable-length encodings:

- **varint**: unsigned LEB128, at most 5 bytes for a 32-bit value. Seven bits per byte, least
  significant group first, high bit set on every byte but the last.
- **zigzag**: a varint holding a signed 32-bit value as `(n << 1) ^ (n >> 31)`. Decode with
  `(v >> 1) ^ -(v & 1)`.

Deltas are taken modulo 2^32, so add them back with 32-bit wraparound. Angle deltas are modulo 2^16.

### Header

32 bytes.

| Offset | Type | Field | |
|---|---|---|---|
| 0 | char[4] | magic | `QLUC` |
| 4 | u16 | version | `1`. |
| 6 | u16 | header_size | `32`. Records start at this offset. |
| 8 | i32 | slot | Client number. |
| 12 | i32 | gamestate_seq | Netchan sequence of the gamestate message. The `.dm_91`'s first block has the same sequence. |
| 16 | i32 | server_time | `sv.time` when the gamestate went out. |
| 20 | i32 | server_time_bias | The client's `oldServerTime` at that point. Nonzero after a map change, until the client acknowledges the new gamestate; the snapshots sent meanwhile carry `sv.time + server_time_bias`. |
| 24 | u32 | flags | Bit 0: the file has [results](#results). The other bits are zero. |
| 28 | u8[4] | reserved | Zero. |

### Records

Records follow the header until END. Each starts with one tag byte.

| Tag | Record |
|---|---|
| `0x00`-`0x7F` | COMMAND |
| `0x80` | END |
| `0x81` | GAP |
| `0x82` | PING |
| `0x83` | DROPPED |
| `0x84` | SHOT (results) |
| `0x85` | TRACE (results) |
| `0x86` | TARGET (results) |
| `0x87` | MISSILE (results) |
| `0x88` | DAMAGE (results) |
| `0x89` | LOST (results) |
| `0x8A`-`0xFF` | Not used. Treat as an error, and `0x84`-`0x89` too in a file without results. |

A decoder keeps this state. Every field is zero at the start of the file and after a GAP.

| State | |
|---|---|
| `seq` | Netchan sequence of the packet the last command came in. |
| `sv_time` | `sv.time` when that packet ran. |
| `recv_ms` | When that packet ran, in milliseconds since the gamestate went out. |
| `ping` | The client's ping. |
| `dropped` | `netchan.dropped` for the next packet. Back to zero after that packet's first command. |
| `server_time`, `angles[3]`, `buttons`, `forwardmove`, `rightmove`, `upmove`, `weapon`, `weapon_primary`, `fov` | The last command. |

#### COMMAND (`0x00`-`0x7F`)

One command. The tag's bits say which fields follow. They come in this order:

| Bit | Fields |
|---|---|
| `0x01` NEW_PACKET | zigzag `seq` delta, zigzag `sv_time` delta, varint `recv_ms` delta. |
| (always) | zigzag `server_time` delta. |
| `0x02` | zigzag `angles[0]` (pitch) delta, wrapped to 16 bits. |
| `0x04` | zigzag `angles[1]` (yaw) delta, wrapped to 16 bits. |
| `0x08` | zigzag `angles[2]` (roll) delta, wrapped to 16 bits. |
| `0x10` | varint `buttons`, the new value. |
| `0x20` | 3 bytes: `forwardmove`, `rightmove`, `upmove`, each an int8. |
| `0x40` | u8 mask, then a u8 for each bit set in it: bit 0 `weapon`, bit 1 `weapon_primary`, bit 2 `fov`. The other mask bits are zero. |

A field with its bit clear is the same as in the command before. A command without NEW_PACKET
came in the same packet as the command before it. The first command after a GAP always has
NEW_PACKET set, even if it shared a packet with commands that were dropped. In a file with
results the command's [result block](#the-result-block) follows it straight away.

The fields:

- `server_time` is the time the client stamped on the command. It is the client's own reckoning of
  the server clock, sent as is. qagame clamps it to `[level.time - 1000, level.time + 200]` before
  using it and skips a command less than 1 ms after the one before.
- `angles` are as the client sent them, 0 to 65535 for a full turn: degrees = `a * 360 / 65536`.
- `buttons` is the command's button bitmask, the 16 bits the client sent.
- `forwardmove`, `rightmove` and `upmove` run from -127 to 127.
- `weapon`, `weapon_primary` and `fov` are the bytes the client sent.
- `seq` is the incoming netchan sequence of the client's packet.
- `sv_time` is the server's level clock when that packet ran. It moves once per server frame,
  25 ms at `sv_fps 40`, so several packets can share one value.
- `recv_ms` is the server's monotonic clock when that packet ran. A dedicated server runs each
  packet as soon as it arrives, so this is close to the arrival time.

The engine reads each 16-bit field through `MSG_ReadDeltaKey`, which XORs in the message key with
a 17-bit mask. Bit 16 of the engine's `angles` and `buttons` is therefore a bit of the key. The
file keeps the low 16 bits only. qagame casts the angles to `short`, so it never sees bit 16 of
those either.

#### END (`0x80`)

varint `dropped`, varint `flags`. The last record in the file. `dropped` is the total of every GAP
in the file. Flags bit 0 is set if the player's level went to none before the segment ended (see
[Turning it on](#turning-it-on)), and no commands were recorded after that. A file without END was cut short: a `.part` from a server that
died.

#### GAP (`0x81`)

varint `count`. That many commands ran here and are missing from the file. Reset the state to
zero after reading it. In a file with results the count can be 0: records were lost that came with no
command, such as DAMAGE between commands.

#### PING (`0x82`)

zigzag delta of `ping`, in milliseconds. Written ahead of a packet's first command when the
ping changed since the last PING. The engine works it out once per server frame from the
client's acknowledgements, and uses 999 when it has none.

#### DROPPED (`0x83`)

varint. The engine's `netchan.dropped` for the packet whose first command comes next: how many
packets it saw go missing just before it. Only written when nonzero.

### Decoding

```python
def decode(buf):
    assert buf[:4] == b"QLUC"
    version, header_size = struct.unpack_from("<HH", buf, 4)
    results = struct.unpack_from("<I", buf, 24)[0] & 1
    pos = header_size
    st = reset()
    while True:
        tag = buf[pos]; pos += 1
        if tag < 0x80:
            if tag & 0x01:
                st.seq = wrap32(st.seq + zigzag())
                st.sv_time = wrap32(st.sv_time + zigzag())
                st.recv_ms += varint()
            st.server_time = wrap32(st.server_time + zigzag())
            for i in range(3):
                if tag & (0x02 << i):
                    st.angles[i] = (st.angles[i] + zigzag()) & 0xFFFF
            if tag & 0x10:
                st.buttons = varint()
            if tag & 0x20:
                st.forwardmove, st.rightmove, st.upmove = struct.unpack_from("<bbb", buf, pos); pos += 3
            if tag & 0x40:
                mask = buf[pos]; pos += 1
                if mask & 1: st.weapon = buf[pos]; pos += 1
                if mask & 2: st.weapon_primary = buf[pos]; pos += 1
                if mask & 4: st.fov = buf[pos]; pos += 1
            emit(st)            # one command
            st.dropped = 0
        elif tag == 0x80:
            dropped, flags = varint(), varint()
            break
        elif tag == 0x81:
            count = varint()    # commands missing here
            st = reset()
        elif tag == 0x82:
            st.ping = wrap32(st.ping + zigzag())
        elif tag == 0x83:
            st.dropped = varint()
        else:
            raise ValueError("unknown tag")
```

### Worked example

The start of a file recorded from a real client on slot 2.

```
51 4c 55 43 01 00 20 00 02 00 00 00 05 00 00 00 82 37 9f 01 00 00 00 00 00 00 00 00 00 00 00 00
```

`"QLUC"`, version 1, header size 32, slot 2, `gamestate_seq` 5, `server_time` 27211650
(`0x019f3782`), `server_time_bias` 0, flags 0 (commands only), then the 4 reserved bytes.

```
82 12
```

PING. Zigzag `0x12` is +9, so `ping` is 9.

```
51 12 cc 91 fa 19 e3 19 9a 91 fa 19 02 05 02 82
```

COMMAND with NEW_PACKET (`0x01`), buttons (`0x10`) and the weapon mask (`0x40`). The state is
all zero, so each delta is the value itself:

| Bytes | Field | Value |
|---|---|---|
| `12` | `seq` | +9 = 9 |
| `cc 91 fa 19` | `sv_time` | +27214950 = 27214950 |
| `e3 19` | `recv_ms` | +3299 = 3299: the first command ran 3.3 s after the gamestate went out, while the client loaded the map. |
| `9a 91 fa 19` | `server_time` | +27214925 = 27214925 |
| `02` | `buttons` | 2 |
| `05` | weapon mask | bits 0 and 2: `weapon` and `fov` follow |
| `02` | `weapon` | 2 |
| `82` | `fov` | 130 |

No angle bits and no move bit, so the angles and moves stay 0.

```
01 02 00 04 52
```

COMMAND with NEW_PACKET only: `seq` +1 = 10, `sv_time` +0 = 27214950 (same server frame), `recv_ms`
+4 = 3303, `server_time` zigzag `0x52` = +41 = 27214966. Everything else repeats.

```
82 06
01 02 32 03 04
```

PING +3 = 12. Then the next packet: `seq` 11, `sv_time` +25 = 27214975 (the next frame at `sv_fps 40`),
`recv_ms` +3 = 3306, `server_time` +2 = 27214968.

The file ends:

```
80 00 00
```

END: 0 commands dropped, flags 0.

Results
-------

With `sv_demoRecord 3`, or `DemoInput.RESULTS` for a player, the header's flags have bit 0 set.
Every command is followed by what it did, and the hits the player's missiles deal between commands
are in the file at the time they land. The records above don't change.

Where each part comes from, in qagamex64.so build 1069:

- The result is the playerState after `ClientThink` returns, read in the same export-table
  wrapper that takes the command.
- The status repeats `ClientThink_real`'s own tests (`0x159df0`), in its order, just before it
  runs.
- `FireWeapon` (`0x19b3d0`) runs once for each `EV_FIRE_WEAPON` the move produced, and
  `CheckGauntletAttack` (`0x199060`) runs before the move while the gauntlet is out with attack
  held. Each call is a SHOT.
- Every `trap_Trace` and `trap_TraceCapsule` qagame makes during a SHOT is a TRACE. They come from
  qagame's syscall table, so they are the traces the game ran, spread included.
- For the hitscan weapons `HAX_Begin` (`0x17b7a0`) moves the other players back with
  `trap_LinkEntity`. Each player it links before the shot's first trace is a TARGET.
- `G_Damage` (`0x172010`) adds what it takes from a client's health and armour to that client's
  `damage_blood` and `damage_armor`. The difference across the call is a DAMAGE.

### The result block

In a file with results each COMMAND is followed straight away by its result block. It starts with
a u8 mask, and the parts it sets follow in this order:

| Bit | Fields |
|---|---|
| `0x01` STATUS | u8 status. Clear: status 0, the command ran. |
| `0x02` TIME | zigzag `commandTime - server_time`. Clear: `commandTime` is the command's `server_time`. |
| `0x04` MOTION | u8 sub-mask, then a zigzag delta for each bit set: bits 0-2 `origin[0..2]`, bits 3-5 `velocity[0..2]`. |
| `0x08` PMOVE | u8 sub-mask, then the new value for each bit set: bit 0 varint `pm_type`, bit 1 varint `pm_flags`, bit 2 varint `groundEntityNum`, bit 3 zigzag `viewheight`. |
| `0x10` DELTA | u8 sub-mask, then a zigzag delta of `delta_angles[i]` for each of bits 0-2 set. |

A sub-mask is only present when its bit is set in the mask, and it is never zero. A part whose bit
is clear has the value of the last result block. Like the rest of the state these start at zero
and go back to zero at a GAP, so the first result after either spells out every nonzero value.

Origin and velocity are coded as the floats' 32-bit patterns. The delta is taken on the bit
pattern read as an int32, modulo 2^32, so the floats come back exactly. In Python:
`struct.unpack("<f", struct.pack("<I", bits & 0xFFFFFFFF))[0]`.

Status 1 and 7 end the block after the status byte, and the state stays as it was. A player
following someone has the followed player's playerState, which isn't theirs to record.

The values are the playerState's once the command has run:

- `commandTime` shows qagame's clamp. A command stamped more than 200 ms ahead of `level.time`
  comes back with a negative TIME, one more than 1000 ms behind with a positive one. When the
  command didn't move the player, `commandTime` is whatever it was before.
- `pm_flags` bit 0 (`PMF_DUCKED`) is set while the player is crouched. `0x40` is knockback.
- `pm_type` 2 is a spectator and 3 is dead.
- `groundEntityNum` is 1023 in the air and 1022 on the world.
- `delta_angles` change when the player spawns or teleports, and when qagame holds pitch at its
  limit.

| Status | Name | What `ClientThink_real` did |
|---|---|---|
| 0 | RAN | Moved the player. Never written: a block without STATUS ran. |
| 1 | NOT_CONNECTED | Nothing: `pers.connected` wasn't `CON_CONNECTED`. |
| 2 | STALE | Nothing: after the clamp the command was less than 1 ms past `commandTime`, and the player wasn't following anyone. |
| 3 | INTERMISSION | Intermission: the command can only toggle the player's ready flag. |
| 4 | PAUSED | The match is paused: `commandTime` was brought up to date and `pm_flags` got `0x100`. |
| 5 | SPAWNED | A deferred spawn was due: the command spawned the player and went no further. |
| 6 | SPECTATOR | Ran a spectator's free-flying move. |
| 7 | FOLLOWING | Nothing: the player follows someone, or starts to with this command. |
| 8 | INACTIVE | Moved the player to the spectators for inactivity. |

### Records from the command

After the result block come the records the command made, in the order the game made them, up to
the next COMMAND, PING, DROPPED, GAP or END. DAMAGE records with the OUTSIDE flag can appear among
them too: those belong to no command.

Floats in these records are 4 bytes each, IEEE 754 little-endian, as the game had them.

#### SHOT (`0x84`)

u8 `weapon`, u8 flags, then zigzag `rewind_time - sv_time` if REWIND is set.

`weapon` is the weapon the game fired with: 1 gauntlet, 2 MG, 3 SG, 4 GL, 5 RL, 6 LG, 7 RG, 8 PG,
9 BFG, 10 grapple, 11 NG, 12 prox, 13 CG, 14 HMG. Every SHOT without PROBE is one
`EV_FIRE_WEAPON`.

- `0x01` PROBE: the gauntlet's reach check, which runs whether or not the gauntlet then attacks.
  It attacks only if the check found something it can damage, and that attack is a SHOT of its
  own later in the same command: weapon 1 with no TRACE, then the DAMAGE.
- `0x02` REWIND: the other players were moved back for this shot. That happens for MG, SG, LG, RG,
  CG and HMG when `g_lagHaxMs` and `g_lagHaxHistory` are both set. `rewind_time` is the time
  `HAX_Begin` was given: the command's `commandTime`, but no earlier than `sv_time - g_lagHaxMs`.
  The TARGET records show where that put each player.

#### TARGET (`0x86`)

varint `client`, u8 flags, 3 floats `origin`, then 3 floats `mins` and 3 floats `maxs` if BOX
(`0x01`) is set.

One for each other player the rewind moved, all of them ahead of the shot's first TRACE.
`origin`, `mins` and `maxs` are the entity's `r.currentOrigin`, `r.mins` and `r.maxs`: what the
shot's traces were tested against. Without BOX the box is the one in the last TARGET for the same
client since the start of the file or the last GAP. A shot without REWIND has no TARGET.

#### TRACE (`0x85`)

u8 flags, then these fields in order:

| Flag | Fields |
|---|---|
| `0x01` START | 3 floats `start`. Clear: the same as the last TRACE of the same SHOT. The first TRACE of a SHOT always has it. |
| `0x02` BOX | 3 floats `mins`, 3 floats `maxs`, the box swept along the trace. Clear: a point trace. |
| (always) | 3 floats `end`, the end the game asked for. |
| `0x08` STOPPED | 3 floats `endpos`, where the trace stopped. Clear: `endpos` is `end`. |
| (always) | varint `entityNum` of what it hit: 0-63 a client, 1022 the world, 1023 nothing. |
| (always) | varint `surfaceFlags` of the surface it hit. `0x10` is sky, where a shot ends without an impact. |
| `0x40` CONTENTS | varint `contents` of what it hit. Clear: 0. The railgun adds its headshot damage when this has `0x400`. |

The other flags: `0x04` CAPSULE, the game used `trap_TraceCapsule`, which tests players as
capsules (`g_playerCylinders`). `0x10` STARTSOLID and `0x20` ALLSOLID are the trace's own.

A bullet's direction is `end - start`. MG, HMG and CG trace once for each bullet with its spread
already in `end`, and the shotgun traces once for each of its 20 pellets. The railgun traces up to
four times, through each player it hits. Each of these weapons, and the lightning gun, calls
`G_Damage` as soon as a trace finds a target, so the DAMAGE for a hit comes straight after its
TRACE. Not every TRACE is a bullet: with `g_railJump` set, the railgun first traces 120 units ahead
to decide whether to push the shooter back.

#### MISSILE (`0x87`)

varint entity number of a missile the SHOT launched: an `ET_MISSILE` entity owned by the player
that wasn't there before the shot. They come after the shot's other records. GL, RL, PG, BFG,
grapple, NG and prox launch missiles.

#### DAMAGE (`0x88`)

varint `target`, varint `take`, varint `armor`, u8 `mod`, u8 flags, then varint `inflictor` if
INFLICTOR is set, then zigzag `time - sv_time` if OUTSIDE is set.

One for each `G_Damage` call with this player as the attacker and a client as the target, that
took any health or armour. The target can be the player themself.

- `take` is what came off the target's health. It can be more than they had left.
- `armor` is what came off their armour.
- `mod` is the means of death.
- `0x01` SPLASH: splash damage. Clear: a direct hit.
- `0x02` INFLICTOR: the damage came from another entity, the missile whose entity number
  follows. It's the one in the latest MISSILE with that number.
- `0x04` IN_SHOT: dealt during a SHOT of this command.
- `0x08` OUTSIDE: dealt between commands, by a missile or its splash. `time` is `sv_time` plus the
  delta, and leaves the state's `sv_time` as it was.
- `0x10` DEAD: the target's health was 0 or less before the hit.
- `0x20` KILLED: this hit took the target's health to 0 or less.

A DAMAGE without OUTSIDE was dealt while the command ran, at its `sv_time`.

#### LOST (`0x89`)

varint `count`. The command made more records than the 8 KB the server holds for one command,
and at least `count` of them are missing. It comes after the command's other records.

### Decoding results

On top of the loop in [Decoding](#decoding), when `results` is set. `float_bits` is the state's
six origin and velocity bit patterns, and `boxes` holds each client's last TARGET box.

```python
def result(st):                 # straight after each COMMAND
    mask = byte()
    status = byte() if mask & 0x01 else 0
    if status in (1, 7):
        return status
    st.command_time = wrap32(st.server_time + (zigzag() if mask & 0x02 else 0))
    if mask & 0x04:
        sub = byte()
        for i in range(6):
            if sub & (1 << i):
                st.float_bits[i] = (st.float_bits[i] + zigzag()) & 0xFFFFFFFF
    if mask & 0x08:
        sub = byte()
        if sub & 1: st.pm_type = varint()
        if sub & 2: st.pm_flags = varint()
        if sub & 4: st.ground = varint()
        if sub & 8: st.viewheight = zigzag()
    if mask & 0x10:
        sub = byte()
        for i in range(3):
            if sub & (1 << i):
                st.delta_angles[i] = wrap32(st.delta_angles[i] + zigzag())
    return status

# in the tag loop:
elif tag == 0x84:               # SHOT
    weapon, flags = byte(), byte()
    rewind_time = wrap32(st.sv_time + zigzag()) if flags & 0x02 else None
    shot_start = None
elif tag == 0x85:               # TRACE
    flags = byte()
    if flags & 0x01: shot_start = floats(3)
    box = (floats(3), floats(3)) if flags & 0x02 else None
    end = floats(3)
    endpos = floats(3) if flags & 0x08 else end
    entity, surface = varint(), varint()
    contents = varint() if flags & 0x40 else 0
elif tag == 0x86:               # TARGET
    client, flags = varint(), byte()
    origin = floats(3)
    if flags & 0x01: st.boxes[client] = (floats(3), floats(3))
elif tag == 0x87:               # MISSILE
    entity = varint()
elif tag == 0x88:               # DAMAGE
    target, take, armor, mod, flags = varint(), varint(), varint(), byte(), byte()
    inflictor = varint() if flags & 0x02 else None
    time = wrap32(st.sv_time + zigzag()) if flags & 0x08 else st.sv_time
elif tag == 0x89:               # LOST
    count = varint()
```

`commandTime` isn't kept from one block to the next: it is worked out again for every command
that has a block past its status.

Packets
-------

Every command carries the packet it came in. Between two packets that ran a command, `seq`
goes up by one more than the packets that ran nothing. Some of those were lost on the way, and
DROPPED gives the engine's count of them for the packet that follows. The engine only keeps that
count for the latest packet, so a loss just before a packet that ran no command is not in the
file. The rest arrived and ran nothing: their commands had all run already, or they carried no
move at all. The engine keeps no count of packets that arrive out of order or twice. It throws
them away without a trace, so they are not in the file either.

Lining up with the demo
-----------------------

The `.dm_91`'s first block has sequence `gamestate_seq`. Each snapshot carries the playerState as
it stood after the last command run before it. `playerState.commandTime` is that command's
`server_time`, after the clamp above.

The view angles in a snapshot follow from that command and the snapshot's `delta_angles`. qagame
(`PM_UpdateViewAngles` in build 1069) computes, for each axis:

```c
viewangles[i] = (float)(short)(cmd.angles[i] + ps->delta_angles[i]) * (360.0f / 65536);
```

It holds pitch to ±16000 short units by rewriting `delta_angles[0]`, so the `delta_angles` in the
snapshot are already the adjusted ones. It leaves the angles alone when `pm_type` is 5 or 6, and
for a dead player who isn't spectating. A teleport or respawn sets the angles outright after the
command ran. Outside those cases the result matches the demo's `viewangles` exactly.

Protocol 91 also puts that command's `forwardmove`, `rightmove`, `upmove` and `fov` in the
playerState, so a snapshot shows them too. The demo has the attack button only as `EF_FIRING`
(`0x100`) in `eFlags`. The other buttons, `weapon_primary`, and every command that ran between
two snapshots appear nowhere in it. In the session below, 20,972 of 25,008 commands (84%) ran
between snapshots.

### Results against the demo

A snapshot is built at the end of a server frame, after the frame has run. The commands it
reflects are those whose `sv_time` is earlier than the snapshot's `serverTime`, and the OUTSIDE
DAMAGE up to and including its `serverTime`.

- **Movement.** The snapshot's `origin` and `velocity` are the result of the last command before
  it, bit for bit, unless the frame in between moved the player: knockback from damage dealt in
  the frame by someone else (the snapshot shows the lost health or armour, and `pm_flags` usually
  gains `0x40`), a mover underfoot, or the move to the intermission spot. Compare zeros without
  their sign. The demo sends a float that is a whole number as an integer, so a `-0.0` in the
  result arrives as `+0.0`.
- **Spawns.** `ClientSpawn` runs a command itself, outside the file, and sets `PMF_RESPAWNED`
  (`0x200`) in `pm_flags`. Until the player's next command, the snapshots show that run, and
  their `commandTime` matches no command in the file. A match start respawns everyone, and the
  server ignores the client's commands until it has caught up with the restart, so this can last
  several snapshots.
- **Shots.** Each SHOT without PROBE is one `EV_FIRE_WEAPON` in the playerState's event ring,
  `events[]` and `eventSequence`. The ring holds the last two events, so a snapshot shows all of
  its events only when no more than two happened since the one before.
- **Hits.** `persistant[1]` goes up by one for each DAMAGE on another player who was alive (DEAD
  clear) and on another team, and down by one for a teammate.
- **Damage by weapon.** The match stats' damage by weapon (`expandedStats.damageDealt`, which is
  what `PLAYER_STATS` reports) goes up by `take + armor` for each DAMAGE on another player who was
  alive and on another team. Instagib counts dead targets too. `STAT_AddDamageStat` (`0x19f5a0`)
  gets the weapon from `mod`:

  | `mod` | Weapon | `mod` | Weapon |
  |---|---|---|---|
  | 1 | 3 SG | 11 | 6 LG |
  | 2 | 1 gauntlet | 12, 13 | 9 BFG |
  | 3 | 2 MG | 23 | 11 NG |
  | 4, 5 | 4 GL | 24 | 13 CG |
  | 6, 7 | 5 RL | 25 | 12 prox |
  | 8, 9 | 8 PG | 31 | 6 LG |
  | 10, 33 | 7 RG | 32 | 14 HMG |

  Every other `mod` counts toward no weapon. Clan Arena, Attack & Defend and Red Rover adjust
  `take` and `armor` after the stats have counted the damage, so in those gametypes the two can
  differ.

Drops
-----

The game thread never waits for the writer. Each command is encoded into a small buffer for its
slot as it runs, and once a frame that buffer goes to the writer thread through the same ring the
demo blocks use. A batch of commands only goes in if it leaves 4 MB of the 16 MB ring free, so
input can never push a demo into a ring-full stop. A batch that doesn't fit is thrown away and
counted: the writer puts a GAP with the count ahead of the next batch, and the total goes in END
and the event. If even the last count of a file can't get through, the server prints a warning
on its standard output.

Size and cost
-------------

Commands only, measured on one real client, 100.8 s on one slot:

- 25,008 commands, 248 a second, each in its own packet.
- 126,077 bytes, 5.04 bytes a command: 75 KB a player-minute.

That player hardly turned: 92 commands moved the view. A command that does nothing but start a
packet costs 5 bytes (tag, `seq`, `sv_time`, `recv_ms`, `server_time`, a byte each). The 92 that
turned cost 10.0 bytes each on average. In the 8.9 minutes of real play below, the commands came
to 6.1 bytes each: 90 KB a player-minute at 247 commands a second.

With results, measured on one real client over 8.9 minutes in four segments (warmup, a match with
a pause, a server stall and intermission, and a second map), with every weapon fired:

- 132,361 commands, 247 a second.
- 2,415,099 bytes: 270 KB a player-minute, between 227 KB and 316 KB in each segment. The
  commands alone come to 808,490 bytes, 90 KB a player-minute, so results make the file 3.0 times
  as large.
- The result blocks take 1,537,410 bytes, 11.6 a command, nearly all of it origin and velocity.
  SHOT, TRACE, TARGET, MISSILE and DAMAGE take 69,199 bytes between them, under 3% of the file.
- Coding a velocity that is a whole number as an integer would save nothing: in the first
  segment, 7 of 20,302 velocity changes were whole numbers.

CPU, from a test harness that feeds the same session's commands through 8 slots at once (a
desktop under WSL):

- Game thread: 36 ns a command to capture and encode it, and 0.7 µs a frame to hand the 8 stages
  to the ring (0.06 µs with input recording off). Eight players at 250 commands a second come to
  about 0.1 ms of game-thread time a second.
- Writer thread: about 55 ns a command.

With results, the same harness adds made-up shots, traces and damage on every slot. It writes 9.4
times what the commands alone take, where real play writes 3 times, so these figures run high:

- Game thread: 24 ns a command before qagame runs it and 91 ns after, which is where the command
  is encoded along with its result, and 10 µs a frame to hand the 8 stages to the ring. Eight
  players at 250 commands a second come to about 0.6 ms of game-thread time a second.
- Writer thread: about 320 ns a command.

`qlx_prof` shows these on a live server as `input capture` and `input result`.
