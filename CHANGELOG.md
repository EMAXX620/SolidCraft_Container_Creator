# Changelog

## 0.5.1 — 2026-12-19
- **Outside edges** (off by default): the edge round the container's bottom and round the lid's top,
  the two that sit on the bed when printed, get a 45° bevel or a radius, chosen separately (or None).
  Size empty = auto (bevel 1.5 mm, radius 2 mm); a bigger size is kept to what fits: at least 1 mm of
  wall and floor (or top) left round the inside corner and the outside corner radius on a rectangular
  container. The pattern margin is measured from where the bevel or radius ends: the container's side
  pattern starts that much higher, and the lid's side and top patterns stop that much further in. A
  slide lid's top is flush with the rim, so it has none.
- The inside-edge fields are now titled *Inside floor edge* and *Inside lid top edge*.
- Rectangular sizes are now titled *Inside Length X* and *Inside Width Y* (were Inside width / Inside depth; the setting names `width` and `depth` are unchanged).

## 0.5.0 — 2026-12-17
- **Inside edges** (on by default): the inside edge round the container's floor and round the lid's top
  get a 45° bevel or a radius, chosen separately for the container and the lid (or None). Size empty =
  auto (bevel 2 mm, radius 3 mm); a bigger size is kept to what fits: half the inside's size, the inside
  corner radius on a rectangular container, and for the lid the room above the container's rim, so the
  closed lid never touches it. A slide lid is a plate and has none.
- **Rotate knurl 45°** checkbox, shown when Knurl is picked for the sides, the lid's sides or the lid's
  top: on the sides the knurl becomes grooves slanting both ways at 45°; on the top the grid turns 45°.

## 0.4.1 — 2026-12-11
- The pictures now follow the shape: with Round picked, every closure, tab style, thread, pattern and lid
  top picture shows a round container; with Rectangular, a rectangular one (29 new rectangular pictures,
  and a round slide picture). Each of those choices is listed once per shape; the rectangular copies'
  values end in `_rect` (e.g. `hex_rect`), which the plugin reads as the plain value. Scripts and agents
  send the plain value with a round container and the `_rect` one with a rectangular container.

## 0.4.0 — 2026-12-11
- Pictures in the dialog: every choice of Shape, Lid closure, Locking tab style, Thread pitch, Thread hand,
  Outside pattern, Lid side pattern, Slots and Lid top pattern now shows a small picture of what it makes
  (41 pictures, 31 images in `images/opt/`, rendered from containers this plugin made).
- No change to the shapes it makes: a 0.3.3 container and a 0.4.0 one with the same settings are the same.

## 0.3.3 — 2026-12-11
- Rectangular slide lid made stronger, as the round one in 0.3.2: the container's wall is now thicker by the
  groove's depth, so a full wall stays behind the groove instead of a 0.8 mm lip (at Wall 2). An 80 × 50
  container with a 2 mm wall is now 86.4 × 56.4 mm outside (was 84 × 54).
- Rectangular twist/diamond with "Whole grooves only": when no whole slanted groove fits a side (a tall
  side on a narrow box), the grooves now run to the margins with a note, instead of the side staying plain.
- README: a Printing section — lids placed "Beside" are upside down (top on the bed), so a lid top
  pattern prints on the bed side; a slide lid is placed the right way up.

## 0.3.2 — 2026-12-09
- Round slide lid made stronger. In 0.3.0 the lip over the groove thinned to a feather where the straight
  rails ran out through the round wall, and could split along its layers. Now:
  - the wall is thicker by the groove's depth, so a full wall (Wall) stays behind the groove all round;
  - the rim is cut down square at the front where the lip would be under 1.5 mm, so every lip ends in a
    blunt end at least 1.5 mm thick;
  - the lid's front is a full-width cap that fills that cut-down part, flush with the outside.

## 0.3.1 — 2026-12-09
- New **Slots** choice (shown when any pattern is Slots): *Short, staggered* (as in 0.3.0) or
  *Full height*: one slot per column running the whole height of the patterned band; on the lid's top,
  front to back as far as the top's outline allows.

## 0.3.0 — 2026-12-09
- Fixed: big pattern combinations (e.g. rectangular snap fit with diamond on container, lid and lid top)
  stopped with "used all 256 host calls". Rectangular side grooves are now made for two sides and turned
  round for the other two (a diamond's second hand is mirrored), round groove profiles and dimple grids
  are copied with sketch patterns, so the same design takes about half the steps. If a design still
  needs more than SolidCraft allows, it stops with a message saying to use a bigger pitch.
- New patterns, on the sides and the lid's top: **Knurl** (flutes and rings crossing; on the top, two
  sets of lines square to each other), **Hex** (honeycomb dimples, 1 mm webs), **Dots** (round dimples)
  and **Slots** (upright slots, staggered). Dimples have 45° sides, so they print on the walls.
- New **Rings round the corners** option (rectangular, on by default): rings and knurl rings run on
  round the rounded corners in one piece.
- **Slide lid on round containers**: a round lid with a front tongue that finishes flush with the
  outside, sliding in a 45° dovetail groove round the back and along straight rails to the front;
  click detent and thumb grip as on the rectangular one.
- Round diamond: the second set of grooves sits half a pitch round and slightly shallower (the same
  profiles made the kernel fail), with a 10 mm pitch at least.

## 0.2.0 — 2026-12-09
- New closure: **FDM thread** (round, and rectangular on the 45° shoulder neck), from the FDM 90° Threads
  table. The size is picked from the opening; thread pitch fine / auto / coarse, right or left hand.
  Auto neck height is about 3 turns.
- New patterns: **Rings** (horizontal V grooves round the wall) and **Diamond** (twist grooves both ways).
  Round diamond uses a 10 mm pitch at least: crossing grooves are slow to cut.
- **Pattern on:** Container + Lid / Container / Lid / Separate. Separate gives the lid its own pattern,
  pitch, depth and twist angle.
- New optional **lid top pattern**: lines, rings or diamond, with its own pitch, depth and angle. On a
  slide lid it replaces the thumb grip.
- Less dense default patterns (pitch 6 mm, depth 0.8 mm) so the preview is quicker.
- Renamed: Inside height → **Total inside height**, Seam height → **Container height** (lid off: inside
  floor to the container's top edge). The setting keys are unchanged.
- Removed: Remember settings, Body name (the folder is always "Container Creator"), the Click detents
  option (TwistLock detents are always on), Cut through and Remove stubs (they belong to the surface
  pattern generator).
- Dialog fields are grouped in order: size, then lid and closure, then patterns. SolidCraft's dialog has
  no section dividers, so there are no rules between the groups.

## 0.1.1 — 2026-12-09
- Slide lid no longer clips into the container at the corners: the dovetail grooves, lid edges and lid
  plate follow the container's corner radius, and the front opening is cut back past the inside's
  rounded corners. (0.1.0 used square corners there: about 8 mm³ overlap.)
- Round twist grooves are cut straight from the swept pieces (faster; square groove ends).

## 0.1.0 — first test build (2026-12-09)
- Container Creator button: round or rectangular containers with a lid.
- Inside height + seam height (lid takes the rest), wall, floor, lid top, clearance.
- Closures: TwistLock (Bayonet / BumpLug, from FDM Threads 2.9.3), Snap fit (rib + groove, finger notches),
  Slide (rectangular, 45° dovetail, detent, thumb grip).
- Outside patterns: flutes and twist, with margins, whole/extend fit and stub removal.
- Tested in SolidCraft: round TwistLock (Bayonet and BumpLug), rect TwistLock (45° shoulder), round and rect
  snap fit, slide (no overlaps after rounding the groove corners and clearing the front opening past the
  inside's rounded corners), round flutes, round twist, rect twist extend, lid placed beside.
- Round twist grooves are cut straight from the swept pieces with square ends (joining them and ramping the
  ends took over 30 s).
- Live hints: lid depth, outside size, wall below the seam, auto seam/neck/turn, pattern bands and depth limits.
