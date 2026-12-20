# Container Creator: developer notes

Makes a container and its lid as two new bodies from one ribbon button, **Container Creator**.
**Needs SolidCraft 0.50 or newer.** The plugin is a WebAssembly component (`craft:plugin@0.1.0`,
capabilities `commands@0.1` and `dialog@0.1`) written in C; it asks for no files, folders or network.

## How a container is built

1. **Plan.** The settings are read and checked into one plan: inside sizes, the heights (the
   container's top edge, the lid's depth), wall thicknesses for the closure, the closure's own sizes
   and the pattern bands. Anything that can't work fails here with a message naming the setting.
   The dialog hook (`dialog-provider.update-fields`) runs the same planner, so the live hints and
   "won't work" lines match what Run makes.
2. **Body and lid.** Sketches and extrudes for the container (outside, inside cut) and the lid.
3. **Closure.**
   - *TwistLock:* lugs on a round neck and tabs in the lid (Bayonet or BumpLug, from FDM Threads
     2.9). The lid is built locked. On a rectangular container the round neck rises from a 45°
     shoulder; every piece the shoulder cut makes is joined back.
   - *FDM thread:* an FDM90 thread from the FDM Threads table (`src/threads_table.h`): the size is
     the smallest whose minor diameter clears the opening, the pitch fine / auto / coarse.
     `solid.coil` of the groove outline, trimmed with a cylinder and cut, on the neck and in the lid.
   - *Snap fit:* a 45°/45° V rib round the neck and a groove in the lid's skirt, optional notches.
   - *Slide:* 45° dovetail grooves (extrude with −45° taper) and a front opening in the container;
     the lid is the same outline less the clearance. The wall is thicker by the groove. Round: the
     groove follows a U (half circle at the back, straight rails to the front), the rim is cut
     down square where the lip over the groove would be under 1.5 mm, and the lid gets a
     full-width front cap flush with the outside.
4. **Patterns** (sides of the container and lid, then the lid's top).
   - Flat faces: grooves are strips clipped to the face's band and extruded inward with a −45°
     taper, which gives V grooves with 45° ends. They are made as tool bodies for the front and
     right faces only; a diamond's second hand is mirrored (`solid.mirror`), and the back and
     left come from a two-copy `solid.pattern.circular`. One combine cuts them all.
   - Rectangular rings round the corners: one V profile per ring, on a plane square to the front
     face, swept once round the outside rounded-rectangle outline.
   - Round: flutes and twist sweep a ring of V profiles (drawn once and copied with
     `sketch.pattern.circular`); rings are one `solid.revolve`. A diamond's second set sits half a
     pitch round and slightly shallower: crossing sweeps that share vertices make the kernel fail.
   - Dimples (hex, dots, slots): one shape and a `sketch.pattern.rectangular` per column set,
     extruded inward with a −45° taper. Round walls: a column of dimples on a plane just outside
     the wall, made into tool bodies, joined, copied round with `solid.pattern.circular`, then cut.
   - Extrude, sweep and revolve of several profiles as new bodies make one body per profile, so
     every `created_bodies` list is collected for the cuts.
5. **Finish.** The lid is moved beside the container ready to print (upside down; a slide lid the
   right way up) or left closed on it. Everything goes into one timeline folder and the sketches
   are hidden.

## Limits that shape the code

- **256 host calls per run** (SolidCraft's plugin limit; a manifest can't ask for more). Every
  command counts, so profiles are drawn once and patterned, and faces are mirrored and copied rather
  than sketched one by one. The plugin counts its calls and stops at 246 with a message telling the
  user to use a bigger pitch; the rest is kept for the final grouping steps.
- **Fuel 2 × 10¹⁰** (`limits.fuel` in the manifest): clipping many slanted strips is arithmetic-heavy.
- **30 s deadline.** Round twist and diamond are the slowest; round diamond is limited to a 10 mm
  pitch or more.

## Files

The source isn't in this repository: each release has it as `container-creator-source.zip`, next to
the plugin package. Unzip it and build from its folder.

| Path | What it is |
|---|---|
| `src/container.c` | The plugin: planner, builders, patterns, dialog hints |
| `src/threads_table.h` | FDM90 thread sizes (from FDM Threads) |
| `genmanifest.py` | Writes `plugin.json`: the settings, their order and visibility rules |
| `build.sh`, `build_core.sh` | Build with clang (`wasm32`, freestanding) and wrap in the component shell in `template/` |
| `test/mockhost.mjs` | Runs the plugin in a mock SolidCraft host and prints the commands it sends |
| `test/check_manifest.py` | Checks `plugin.json` against SolidCraft's manifest rules (and each option picture: PNG, ≤512 KiB, ≤1024 px) |
| `images/opt/*.png` | The option pictures shown in the dialog (`x-solidcraft-image` on each `oneOf` choice, set in `genmanifest.py`'s `IMG` table). `name.png` is the round picture, `name_rect.png` the rectangular one: for the fields in `BY_SHAPE` each choice is listed once per shape with an `x-solidcraft-when` on `shape`, so the dialog shows only the pictures for the shape picked. The dialog needs every value in a list to be different, so the rectangular copies end in `_rect`; `opt_str` in `container.c` drops that ending, and `genmanifest.py` widens every condition on these fields to accept both |
| `tools/rend.c`, `tools/topng.py` | The renderer that made them: STL in, flat-shaded orthographic view with black edges out |

### Remaking the option pictures

1. Run the plugin in SolidCraft with the settings for the picture (lid `On`, or lifted and tilted 45° to show a closure) and export the bodies with *Export STL*.
2. `gcc -O3 -march=native -ffast-math -o rend tools/rend.c -lm`
3. `./rend part.stl out.rgba 768 45 30 58 134 255 3` (size, yaw, pitch, colour, supersampling; lid tops use yaw 0, pitch 55; thread close-ups pitch 20)
4. `python3 tools/topng.py out.rgba images/opt/name.png 768` crops, squares and saves it at 384 px.

```sh
sh build.sh                                   # builds build/container-creator.zip
node test/mockhost.mjs build/core.wasm container '{"shape":"rectangular","closure":"slide","pattern":"hex"}'
python3 test/check_manifest.py plugin.json
```

## Testing in SolidCraft without installing

Copy the package folder (named after the plugin id) into a folder SolidCraft's agent tools may
read, give it a different id (for example `container-creator-dev`) so the installed plugin's
approvals don't block it, then `plugin.inspect` for the approval hash and `plugin.run` with the
path, approval, entry `container` and the settings. The reply reports the host calls and fuel used.
