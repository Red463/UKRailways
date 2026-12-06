# Release notes: 1.0.0-rc.8

- Classic and modern footbridge decks now form open corners. Railings follow the exposed edges, and stair entrances stay clear.
- Footbridge stair models render up to 53 fewer hidden faces per block. FPS gains depend on the scene and shader settings.
- If an existing corner retains its old railings, break and replace a deck block at the join to refresh the nearby pieces.

This is a **prerelease candidate** for Minecraft 1.21.1, NeoForge 21.1.251 and
Create 6.0.10. Existing world data and block/item IDs are preserved.

- Fix automatic-door issue #2: closed panels meet without a gap, standalone
  panels fill the opening, and white Keep clear / Automatic Door stickers replace
  the blue notices. A fully closed door now requires a sensor or redstone to open;
  occupancy protection still holds or reverses an already open or moving door.
- Add automatic sliding station doors with attachable proximity sensors, optional
  chimes and synchronized double-width entrances. Includes redstone operation,
  occupancy protection, separate sensor recovery and original UK-style glass-door
  artwork. See [Automatic Doors](https://github.com/Red463/UKRailways/wiki/Automatic-Doors).
- Cache shader-compatible UK curve geometry on the GPU, avoiding repeated Iris
  vertex preparation while retaining distant sleeper detail. Reduce rail-cap
  vertices, preserve intact junction quads and retain dense same-tick cache entries.
- Prevent repeated junction geometry rebuilding while a schematic preview is
  visible. Previews use ordinary sleepers; placed junctions retain overlap clipping.
- Includes rc.2 UK curve compatibility rendering for Colorwheel shader backends,
  restoring the reproduced missing sleeper detail with shaders still enabled.
- Includes compact gantry-top mainline signal stems and floor mounting plates.
- Includes Greater Anglia train kits/manufacturing, stations, information displays,
  signs, tickets, crossings, gantries, track and road-building features documented
  in the player guide.

The player guides cover installation, footbridge placement and contraption
assembly. Check the listed dependency versions before updating a modpack.

Download the ordinary JAR from GitHub Releases. Do not put GitHub's automatic
source ZIP/TAR or an entire release archive in the mods folder.
