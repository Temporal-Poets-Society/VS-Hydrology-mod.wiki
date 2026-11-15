# Troubleshooting

## Questions

**My channel doesn't fill.**
- It needs to be two blocks wide; a one-block channel carries only about six blocks of flowing water. With Water
  flooding on, a one-block ditch fills too when it is closed in by water or watertight walls, dug outward from the
  water, or at most six blocks long.
- Water fills only up to the level of the water it is dug from, and only where the space is closed in: a channel that
  opens onto lower ground, or a trench whose far end is open, doesn't fill up, unless a river or a large lake feeds it:
  then it carries one layer of water on to the drop.
- A space fills only from enough water: a channel dug from a tiny puddle stays flowing water.
- Deep canals and basins fill up to the feeding level only with **Water flooding** on (see [Settings](Settings)).

**I broke a pond's bank and the water stayed.**
- With no lower ground within 8 blocks of the opening, the pond keeps its water.
- A big enough body of water counts as a lake and keeps its water (its top layer would take longer than a game day to
  drain).
- A pond that reaches into land that isn't loaded can't be measured, so it keeps its water. Break the bank again once
  the land around the pond is loaded.
- A drain saved with the world waits for its pond's land after the world is loaded again; if that land doesn't load
  within about five minutes, the drain is dropped and the pond keeps the rest of its water.

**The water from my pond disappeared.**
Water running down an open valley past the edge of the loaded land runs off there, as it would into the sea. Water that
reaches the sea, a river or a large lake joins it without making it rise.

**My dam across a river doesn't fill.**
- The stretch of river behind the dam must be closed in by higher ground; a dam no higher than the banks raises nothing.
- The pool fills over loaded land only. A dam whose river runs on into land no one has loaded waits for it and starts
  by itself when that land is loaded, as long as the dam's own land stays loaded.
- A dam waiting for a draining pond beside it, or for its turn among the 8 pools that can fill at once, gives up after
  20 minutes, with a line in the log. To start it again, place another block on the dam next to the river's water (in
  a column beside the water, at the water's height or up to four blocks above it). A block elsewhere on the dam, or
  reloading the world, doesn't restart it.
- Filling takes time: the river adds up to 64 blocks of water a second, less for a small river.
- Rivers fill dammed pools in Earth worlds only.

**There is white water where I didn't expect it.**
Water that falls two blocks or more becomes rapids. Fill the drop back to less than two blocks and it calms again,
except where Earth draws rapids on its rivers.

**Can I carry the sea away in a bucket?**
Only if vanilla's **Prevent liquid source transport by buckets** is off. Turning it on is strongly recommended.

**I changed Water flooding and nothing happened.**
The server uses the new value at once, but only for water that changes from then on. Players' games learn the new value
when they next join; reloading the world is the safe way. In an Earth world, flooding stays off while Earth's river
query isn't working (the log says so at the start), whatever the setting says.

## Known limits of 0.6.2

- Made and tested for Earth worlds. Play outside Earth worlds has not been tested for this version.
- Ponds and dams work on loaded land only: a pond reaching land that isn't loaded keeps its water, and a dam's pool
  waits for unloaded river land. A draining pond or filling pool saved with the world waits for its land after the
  world is loaded again (a drain for about five minutes).
- At most 8 dammed river pools fill at the same time, and at most 256 dams wait; a waiting dam gives up after 20
  minutes. As built, a dam whose river runs into unloaded land keeps taking one of the 8 places for most of each
  minute while it waits, so several such dams at the edge of loaded land can keep other dams waiting until they give
  up. To be fixed in a later version.
- A river pool rises at most 32 blocks above the river's surface, and stops at a layer wider than 16,384 blocks or
  with more than 64 places where it would spill.
- No water wheel has been built at a dam in testing yet; at a mill race fed by a river or a lake, a wheel turns in the
  rapids.
- Dams don't give way, and a river below a diversion doesn't dry out.
- Only fresh water makes rapids: the game has no salt rapid water.
- A lone rapid source block with no other source beside it (a vanilla spring) is left as it is.
- Not compatible with Realistic Water or Realistic Rapids.

## Logs

Hydrology writes to the server log, `VintagestoryData/Logs/server-main.log`. Its lines begin `Hydrology:` and say at
each start whether Water flooding is on and why, any feature switched off (after a game update, or after 50 errors
within a minute, until the world is restarted), and why a dam's pool stopped below its crest. `/hydrology stats` counts
what the rules have done. When you report a problem, include the log and the versions of Hydrology, Earth and the game.
