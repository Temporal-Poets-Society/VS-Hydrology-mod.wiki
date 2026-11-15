# How it works

Hydrology works through the game's own water: when a block next to water changes, the game updates the water there,
and Hydrology's rules decide what that update does. The server decides everything; players' games see ordinary block
changes. Still water costs nothing, and every search is kept small. Most rules can be switched off in
`ModConfig/hydrology.json` (see [Settings](Settings)).

## Channels fill

**Vanilla:** water spreads at most a few blocks from a source block. A channel dug from a river carries a short tongue
of flowing water that thins out and stops.

**Hydrology:** a channel two blocks wide, dug from a river, a lake or the sea, fills with source water to its end, fresh
or salt, whether you open it last or dig it outward from the water. A channel one block wide still carries about six
blocks of flowing water, as in vanilla. With Water flooding on, a one-wide ditch fills too when it is closed in by
water or by watertight walls, when you dig it outward from the water, or when it is at most six blocks long.
- An open channel from a large lake (4,096 blocks of water or more) or a river carries one layer of its water on to
  where the ground falls away, and the stretch below the drop fills to its banks, fed from the water above. Such an
  open channel from a small pond stays flowing water; a closed one fills when the pond holds enough water (below).
- Flowing water resting on source water, with source water on three sides, turns into source water too.

## Deep canals and basins fill (Water flooding)

With **Water flooding** on (the default), deep canals and basins fill layer by layer up to the level of the water that
feeds them: water finds its level, as in communicating vessels.
- Long canals dug out whole fill, and a canal joining a river to the sea fills from each end.
- An enclosed pocket fills too: a basin dug into a river's edge, or a one-block nook or ditch closed in by water or by
  watertight walls (a fence or a slab lets water through, so it isn't a wall).
- It fills only from water at least as deep as the water under the cell, and not a cell with a dry ledge beside it.
- The natural rivers of Earth worlds keep their own steps and levels; of this rule, only enclosed pockets fill in them.

Water flooding is a setting of each world, which can be changed later: see [Settings](Settings).

## Water stands only where something holds it

Water fills a space only when the space is closed in by ground and water up to that level.
- A trench, a canal or a walled basin fills to the level of the water it is dug from, and no higher.
- Water poured above the sea, into a lake with an outflow or open shores, or onto open flat land raises nothing and
  floods nothing. A pool spilling over a cliff into the sea doesn't make the sea climb.
- A space fills only from water that could fill it: the water around it, counted from the space's floor up, must be at
  least half as much as the space (a natural river always counts). A canal dug from a lake, a pool, the sea or a river
  fills; a bucket emptied over a closed pond doesn't raise the pond.

## Smooth steps

**Vanilla:** water stepping down one block onto lower water stands as a vertical face.

**Hydrology:** it settles into a ramp of flowing water on the lower pool, with no vertical face. Water in the air is
falling water: no column of still water stands in a waterfall.

## Rapids and water wheels

Where the water surface drops two blocks or more close to a source's edge, the edge becomes rapid water,
and the water below runs as rapid falls and rapid ramps. That is a single drop of two or more, or a chute of one-block
steps close together. Fill the drop back to less than two and the water calms again. A lone one-block step stays an
ordinary ramp.
- A vanilla water wheel turns in rapid water (the game's wheels need fast-flowing water, which only rapid water is), so a
  mill race fed by a river or a large lake needs only a two-block drop; two one-block steps close together also work.
  A small pond opened onto lower ground drains, and its race runs dry.
- A wheel over one of Earth's natural rivers draws more power where the river is steep and carries a lot of water: up
  to three times as much.
- Only fresh water makes rapids (the game has no salt rapid water).
- Rapid water throws less foam than vanilla's, so a river of rapids doesn't snow white particles (a setting of each
  player's own game).

## A pond you break open drains

**Vanilla:** breaking a pond's bank lets out a few blocks of flowing water; the pond stays full.

**Hydrology:** when you break a pond's rim or bank, the water above the opening runs out over time and downhill, and
collects where it comes to rest: the same amount of water, somewhere lower.
- It drains about one block of water a second for each block of the opening's width and each block of water above the
  opening's floor, so you see the stream. A small pond empties its top layer in under a minute.
- A body of water whose top layer would take longer than a game day to drain keeps its water, as a lake does. That
  depends on the opening as well as the size: an 81 × 81 lake holds against an opening two blocks wide and one deep, but
  drains through one three wide or two deep.
- With no lower ground within 8 blocks of the opening, the pond keeps its water.
- The sea, rivers and large lakes take the water without rising.
- A hollow below that can hold only part of the water takes the whole layers it can hold; the pond keeps the rest.
- Water running down an open valley past the edge of the loaded land runs off there.
- A drain still running when the world is saved goes on after it is loaded again, once its pond's land is loaded (if
  that land doesn't load within about five minutes, the drain is dropped and the pond keeps its water).

## Dams

A block you place across a channel or stream that is fed by a lake or a river raises the water behind it to the dam's
top. The lake or river then spills over the crest, and a fall of two blocks or more there makes rapids (no wheel has
been built at a dam in testing yet). Take the dam away
and the raised water drains back to its natural level. A dam built a block at a time works the same as one placed at
once.

**Across one of Earth's rivers:** the river fills the pool behind your dam from its own flow, layer by layer up to the
crest; then a layer runs over the crest and falls past the dam as rapid water. Big rivers fill faster (up to 64 blocks
of water a second). The pool rises at most 32 blocks above the river's surface, and stops at a layer wider than 16,384
blocks or with more than 64 places where it would spill (it counts as open there); at most 8 pools fill at once. The
stretch of river behind the dam must be closed in: a dam no higher than the banks would flood the plain, so it raises
nothing. The river below the dam keeps its level. Opening the dam drains the pool back.

## Earth's calm rivers

In Earth worlds, Hydrology asks Earth where its rivers run, which way and how strongly they flow, and where their
rapids are.
- Every block of a natural river keeps the river's flow, so a block placed in a calm river, or a dug bank, leaves no
  pool of still water around it.
- Calm river surfaces throw no white specks; white water shows only at the drops of steep rivers.
- Where Earth draws rapids, the water stays rapid.
- These rules apply only in the river's own water: a channel you build on a bridge over a river is ordinary water.
- Where Earth's answer for a spot isn't ready yet (its height data is still downloading), the water there waits,
  unchanged, for a minute at most.
- Earth 2.0 does not start without Hydrology 0.6.2 or newer; with it, every new Earth world gets the calm rivers.

## Buckets

Hydrology doesn't change buckets. The game's world setting **Prevent liquid source transport by buckets** (under
Survival challenges) decides whether a bucket can carry source water away; turning it on is strongly recommended, so
the sea and lakes can't be emptied or copied by the bucket.
