# Decorative track overlays

Decorative Create Track Overlay and
Decorative UK Concrete Track Overlay reproduce the corresponding straight,
level track appearance. They are ordinary movable blocks: they have no railway
graph, train path, station attachment or signal connection. Trains cannot use
them as railway track.

## Place beside an independent track

Each item owns one **outer block cell**, one block to the side of the visible
track centre. Its full rail/sleeper model extends inward over the centre cell.
The centre cell remains available for a separately provided invisible/phantom
track. This feature does not create, hide or move functional railway track.

1. Face along the intended straight track direction.
2. Place an overlay in the **left outer cell**. Its visible track centre will be
   one block to your right. Repeat along the span.
3. For a **right outer anchor**, sneak while placing. The track centre will be
   one block to your left instead. Both placements use the same item.
4. Empty-hand right-click the anchor cell to swap its side. Use a Create wrench
   on the top face for quarter-turn rotation; sneak-wrench picks it up.

The thin selection outline marks the owning outer cell. The decorative geometry
has no collision; build a proper bridge deck beneath it. It can be waterlogged.
Do not place both left and right overlays for the same centre span: each already
draws the complete track and two copies would overlap.

## Moving bridges and turntables

Glue or otherwise attach the **outer anchor cells** to your moving bridge using
Create's normal contraption assembly rules. The overlay geometry moves and
rotates with that structure. Keep the independent functional track outside the
moving assembly according to the track-providing mod's rules.

The overlays opt into Create's `movable_empty_collider` tag, which allows their
non-colliding geometry to be captured. They are not in a railway-track tag.

The overlay does not route trains across an open bridge, automatically hide the
underlying track, stop approaching trains or interlock signals. Configure the
actual track and signalling separately. Disassemble in a level alignment;
only straight, level placed pieces are supplied in this version. Diagonals,
slopes, curved connections and junction pieces are not included.

## Crafting

Shapeless recipes, each producing one overlay:

- One Create Railway Track + one Iron Nugget → Decorative Create Track Overlay.
- One UK Concrete Sleeper Track + one Iron Nugget → Decorative UK Concrete Track Overlay.

There is no reverse recipe returning functional rails. Find both items beside
UK Concrete Sleeper Track in the Create: UK Railways creative tab.
