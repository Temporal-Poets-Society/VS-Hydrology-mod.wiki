# Compatibility

## Required on the server and on every player's game

Hydrology must be installed on the server and on every player's game. A player without it can't join a server that has
it, and a player's Hydrology does nothing on a server without it. Players' games use it only for less foam on rapids
and no specks on calm rivers; the server decides all the water.

## Earth

Hydrology was made for Earth's rivers, and Earth 2.0 needs **Hydrology 0.6.2 or newer**.
- Hydrology asks Earth where its rivers run, how they flow and where their rapids are. That gives the calm rivers,
  rapids where Earth draws them, more power for wheels on steep, big rivers, and pools that rivers fill behind dams.
- Earth 2.0 does not start without Hydrology 0.6.2 or newer; with it, every new Earth world gets the calm rivers. Use
  matching releases: Earth 2.0.1 with Hydrology 0.6.2.
- Earth's water table, springs and aquifers are Earth's own; Hydrology handles only how water moves when blocks change.

## Other mods of the Earth suite

- **Cylinder World:** no interaction; both run in every Earth world.
- **Sea:** Sea draws waves and the sea's surface; Hydrology decides where water goes. They are used together in Earth
  worlds.
- **World Map:** no interaction.

## Without Earth

Hydrology runs in other worlds too, with the same rules but without river answers: no calm rivers, no dams filled by
rivers, no extra wheel power, and deep fresh-water basins under a fall don't fill (salt water fills them anywhere).
**Play outside Earth worlds has not been tested for this version.**

## Other mods

- **Realistic Water and Realistic Rapids: not compatible.** They change the same water spreading. Hydrology writes a
  warning to the server log at start if either is installed. Use one or the other.
- Hydrology adds no blocks or items of its own: it changes how the game's own water behaves. Removing it leaves
  no unknown blocks; water already placed stays where it is.

## Game updates

Hydrology hooks into the game's water code. If a game update changes a part it hooks into, Hydrology writes one warning
to the log naming the feature and switches off only that feature (the water rules as a whole, one refinement of them,
the wheels, the foam, or the block-loss workaround). A feature whose hooks throw 50 errors within a minute is switched
off the same way until the world is restarted. It never stops the server. Version 0.6.2 is made for Vintage Story
1.22.

## Saves

- Worlds keep working across Hydrology updates. Water already placed stays as it is; the rules apply to water that
  changes from then on.
- A world without the Water flooding setting (made before Hydrology 0.6.0, or by a dedicated server that didn't list
  it) gets the setting written at its first start with 0.6.2, with the value it was already using.
- Ponds draining and dams filling when the world is saved go on when it is loaded again.
- Removing Hydrology from a world leaves its water as it is; new changes then follow vanilla's rules.
