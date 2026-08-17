minqlxtended extends the Quake Live dedicated server with extra functionality and a Python
plugin API. It is an extension of [MinoMino's minqlx](https://github.com/MinoMino/minqlx), and
it powers [The Purgery](https://thepurgery.com).

Needs **Python 3.12 or later** and a 64-bit Linux server. See the
[README](https://github.com/tjone270/minqlxtended#readme) to build and install it.

### Writing plugins

| Page | What's on it |
| --- | --- |
| [Writing Plugins](Writing-Plugins) | Registering hooks and commands, the plugin lifecycle |
| [Events](Events) | Every event, its arguments, and what a map change looks like |
| [Engine Views](Engine-Views) | `level`, `Entity`, `server`, `match_state` — reading and writing engine memory |
| [Maps and Factories](Maps-and-Factories) | Installed maps, `.arena` data, BSP entities |
| [Console Commands](Console-Commands) | `console_command()` and the two cases that defer |

### Running a server

| Page | What's on it |
| --- | --- |
| [Configuration](Configuration) | Every `qlx_*` cvar |
| [Command List](Command-List) | What the bundled plugins add |
| [Internals](Internals) | Engine offsets, byte patterns, `qlx_prof` |

### Coming from minqlx

[Upgrading](Upgrading) lists every breaking change and what to write instead. Plugins written
for minqlx, or for minqlxtended before v1.0.0, will not load without alteration.

The [plugins repository](https://github.com/tjone270/minqlxtended-plugins) is already ported
and is the best worked example of everything here.