# Settings

Hydrology has one world setting, **Water flooding**, and a config file, `ModConfig/hydrology.json`, for the server's
water rules and each player's water foam.

## Water flooding (world setting)

| | |
|---|---|
| Where | the **Earth** tab of the world creation screen |
| Name in the game | **Water flooding**, a switch |
| World config key | `hydrologyFlooding` (true or false) |
| Default | on |
| Changed later | yes |

Water flooding lets deep canals and basins fill layer by layer up to the level of the water that feeds them, and
enclosed pockets fill (see [How it works](How-it-works)). Off, two-wide channels still fill as described there, but deep
canals and basins don't fill up to the feeding water's level. Ramps, rapids, pond drains and buckets don't depend on
it, and Earth's natural rivers keep their own levels either way. Dams have been tested only with it on.

**Changing it later:** an admin types `/worldconfig hydrologyFlooding true` (or `false`). The server uses the new value
at the next filling, at once, for water that changes from then on; players' games learn it when they next join. The
setting's own description says to reload the world after changing it, and the game's reply to `/worldconfig` says to
restart: either is the safe way.

**Dedicated servers:** a new world made from `serverconfig.json` gets this setting only if its `WorldConfiguration`
lists it. To have flooding on in such a world, add `"hydrologyFlooding": true` to `WorldConfiguration` before the first
start, or set it afterwards with `/worldconfig hydrologyFlooding true`. A world without the setting (also a world from
before Hydrology 0.6.0) gets it written at its first start with the value it was already using, so it shows in the
world settings and can be changed there; for a world that never had it, that is off unless `FillVessels` is on in the
config file. In an Earth world it comes out on, from the mark Earth puts on its worlds (unless `WorldMayFillVessels`
is false). In an Earth world, flooding stays off while Earth's river query isn't working, whatever the setting says.

## The config file: `ModConfig/hydrology.json`

It is in `VintagestoryData/ModConfig/` (on a dedicated server, in its own data folder). The server writes it with the
defaults at its first start (a single-player game is a server too). A game that only joins servers doesn't write one:
to change the foam settings there, create the file with just those settings. Edit it while the game or server is
stopped. If the file can't be read, Hydrology leaves it as it
is, says so in the log, and uses the defaults.

The server's settings decide the water. The three foam settings are read by each player's own game.

Out-of-range values are kept within limits: a negative `RefillOnSource`, `SupplyFactor`, `PondDrainRate` or
`DamFillPerCubic` counts as 0; `PondUnlimitedSeconds` and `DamFillMax` count as at least 1, and `MaxDropScan` as at
least 2.

### Filling

| Setting | Default | What it does |
|---|---|---|
| `Fill` | `true` | channels fill; the master switch for all filling, including Water flooding. Off, it also stops pond drains, dams and river-filled pools |
| `RefillOnSource` | `3` | flowing water resting on source water with this many source sides becomes source water; 0: off |
| `SupplyFactor` | `2` | a space fills only when the water around it, from the space's floor up, is at least 1/2 of the space (a natural river always counts); 0: off |
| `FillPockets` | `true` | with Water flooding on, enclosed pockets fill (a basin in a river's edge, a nook or ditch closed in by water or watertight walls) |
| `VesselsDepth` | `true` | with Water flooding on, fill only from water at least as deep as the water under the cell |
| `VesselsContained` | `true` | with Water flooding on, fill only a cell with no dry ledge beside it |
| `FillVessels` | `false` | older setting: turns Water flooding on in worlds that don't have the world setting |
| `WorldMayFillVessels` | `true` | older setting: lets Earth's older world flags turn Water flooding on in worlds without the world setting |

### Ponds and dams

| Setting | Default | What it does |
|---|---|---|
| `PondRelease` | `true` | a pond a player opens lets its water out downhill; off, it keeps its water, and dams and river-filled pools stop too |
| `PondDrainRate` | `1.0` | blocks of water a second an opened pond lets out, per block of the opening and per block of water above its floor; 0: all at once |
| `PondUnlimitedSeconds` | `2880` | a body of water whose top layer would take longer than this (in seconds; 2,880 is a game day) to drain keeps its water, as a lake |
| `DamFill` | `true` | one of Earth's rivers fills the pool behind a player's dam from its own flow; needs `Fill` and `PondRelease` on |
| `DamFillPerCubic` | `0.1` | blocks of water a second the river puts into a dammed pool, per m³/s of its flow |
| `DamFillMax` | `64` | the most blocks of water a second one dammed pool takes |

### Steps and rapids

| Setting | Default | What it does |
|---|---|---|
| `Flatten` | `true` | one-block steps become ramps (water falling through the air is always falling water) |
| `Rapids` | `true` | drops of two or more become rapids |
| `MaxDropScan` | `384` | the deepest drop measured below an edge, in blocks |
| `QueryRapids` | `true` | where Earth marks rapids, the water is and stays rapid; needs `Rapids` on |
| `QueryFlowLabels` | `true` | Earth's river water keeps the river's flow (the calm rivers) |
| `QueryWheels` | `true` | a water wheel over one of Earth's rivers draws more power from its slope and flow |
| `WheelPowerRef` | `10` | the river's slope (blocks per block) times its flow (m³/s) that doubles a wheel's power |
| `WheelMaxBoost` | `3` | the most a river multiplies a wheel's power |

### Foam (each player's own game)

| Setting | Default | What it does |
|---|---|---|
| `RapidSourceFoam` | `0.2` | how much foam rapid source water throws (1: as much as vanilla) |
| `RapidFlowingFoam` | `0.5` | the same for flowing rapid water |
| `CalmSourceSpecks` | `0` | the same for the white specks on calm source water that has a flow direction, such as Earth's calm rivers, in any world (0: none) |

### Advanced

These are meant to stay as they are; they exist to switch off a part of a rule if it ever misbehaves.

| Setting | Default | What it does |
|---|---|---|
| `Survival`, `FallLabel`, `NoSideFeedFromFalling`, `WakeOnFallLabel`, `LevelRelax` | `true` | how water settles: a source with nothing under it drains, water in the air falls straight down, flowing water finds its level |
| `RapidSourceSheets`, `WakeEdgesOnNewSource`, `LoneVertical` | `true` | details of how rapids spread and calm down |
| `QueryNoVessels` | `true` | no deep filling in natural river water; always on where Earth's river query answers |
| `ChunkPackFix` | `auto` | a workaround for a game 1.22 bug that can lose block changes; `auto` (on for game 1.22), `on` or `off` |

## Buckets

Hydrology has no bucket setting. Vanilla's world setting **Prevent liquid source transport by buckets** (under
Survival challenges; `noLiquidSourceTransport` for `/worldconfig`) decides whether a bucket can carry source water.
Turning it on is strongly recommended.
