# Container Creator for SolidCraft

A [SolidCraft](https://solidcraft.tools/) plugin that makes **3D-print-ready containers with lids** in one click: round or rectangular, with a TwistLock, screw-thread, snap-fit or sliding lid, and optional grooved or dimpled patterns on the sides and the lid's top.

![Containers made with Container Creator: every lid type and pattern](showcase.png)

- **Round or rectangular**, sized by what fits inside: inside diameter, or inside length X × width Y with rounded corners.
- **Four lid closures:** TwistLock (Bayonet or BumpLug), FDM thread, snap fit, and slide.
- **Patterns:** flutes, twist, rings, diamond, knurl, hex, dots and slots on the sides; lines, rings, diamond, knurl, hex, dots and slots on the lid's top.
- **Made to print:** every groove and dimple has 45° sides, so nothing needs supports; the lid can be placed beside the container, ready to print.
- **One button, a smart window:** the window shows only the settings that apply, with live hints that work out the sizes as you type.

> **Test release (0.3.x).** Everything here has been built and checked in SolidCraft, but not every combination has been printed yet. Reports of fits that are too tight or too loose are very welcome in [Issues](../../issues).

## Requirements

- **SolidCraft 0.50 or newer** (desktop).

## Install

1. Download `container-creator.zip` from the [latest release](../../releases/latest).
2. In SolidCraft, open **Preferences > Plugins** and choose **Install plugin…**, then pick the zip.
3. Click **Install**. The plugin asks for no file, folder or network access.

**Container Creator** appears in the ribbon's **Plugins** group and in the **Plugins** menu.

**Upgrading:** remove the old version in **Preferences > Plugins** first, then install the new zip.

## Using it

Click **Container Creator**, pick a **Shape** and a **Lid closure**, set the sizes, and click **Run**. Nothing needs to be selected first. The container and its lid are made as two new bodies, with all their steps in one timeline folder (the sketches are hidden).

<img src="images/dialog-round.png" width="330" alt="The Container Creator window for a round container"> <img src="images/dialog-rectangular.png" width="330" alt="The Container Creator window for a rectangular container">

**Pictures.** Each choice of shape, closure, locking tab style, thread pitch and hand, and every pattern shows a small picture of what it makes, so you can see the difference before you run it. The pictures follow the shape: round pictures for a round container, rectangular ones for a rectangular one.

**Live hints.** Under the size settings a grey line shows what you'll get, and it updates as you type: how deep the lid is, the outside size, the wall at the neck, the TwistLock's turn, the thread size picked. If a setting won't work, the line under it says why, before you click Run.

### Sizes

| Setting | What it sets |
|---|---|
| **Shape** | Round (inside diameter) or Rectangular (inside length X × width Y, inside corner radius) |
| **Total inside height** | The usable height with the lid on: from the inside floor to the underside of the lid |
| **Container height** | The container on its own, lid off: inside floor to its top edge. The lid covers the rest. Empty = 80% of the total |
| **Wall, Floor, Lid top** | Thicknesses. The wall is thickened where a closure needs it, so the lid sits flush with the outside |
| **Inside edges** | On by default: the inside edge round the container's floor and round the lid's top get a **45° bevel** or a **radius** (rounder, like a cup), each chosen on its own or left sharp. Size empty = auto (bevel 2 mm, radius 3 mm); kept to what fits, and the lid's edge stays clear of the container's rim. A slide lid is a plate, so it has none |
| **Outside edges** | Off by default: the edge round the container's bottom and round the lid's top (the two that sit on the bed when printed) get a **45° bevel** or a **radius**, each chosen on its own. Size empty = auto (bevel 1.5 mm, radius 2 mm); kept to what fits, leaving at least 1 mm of wall at the inside corner. The pattern margin is measured from where the bevel or radius ends, so the patterns move over to make room. Also hides elephant's foot. A slide lid's top is flush with the rim, so it has none |

<table>
<tr><td align="center"><img src="images/opt/shape_round.png" width="110"><br>Round</td><td align="center"><img src="images/opt/shape_rect.png" width="110"><br>Rectangular</td></tr>
</table>

### Lid closures

| Closure | How it works |
|---|---|
| **TwistLock** | Push the lid on and turn. **Bayonet:** a long ledge with a thin stop wall and click detents. **BumpLug:** a short, quick turn; a bump clicks into each tab. 2–12 tabs, turn to lock auto or 1/4 to 1/16, clockwise or counterclockwise |
| **FDM thread** | Screws on, with an FDM90 thread (90° profile, 45° flanks) sized to the opening. Pitch fine, auto or coarse; right- or left-hand. Same threads as the [FDM Threads](https://github.com/EMAXX620/SolidCraft_FDM_Threads) plugin |
| **Snap fit** | A 45° rib round the neck clicks into a groove in the lid's skirt. Set the lid overlap and rib height; optional finger notches |
| **Slide** | The lid slides in 45° dovetail grooves from the front, with an optional click detent and thumb grip. The wall is thicker by the groove, so the lips over it stay strong. On a round container the lid runs on straight rails and its front is a full-width cap, flush with the outside |

On a rectangular container, TwistLock and thread lids sit on a round neck that rises from a 45° shoulder.

<table>
<tr><td align="center"><img src="images/opt/closure_twistlock.png" width="110"><br>TwistLock</td><td align="center"><img src="images/opt/closure_thread.png" width="110"><br>FDM thread</td><td align="center"><img src="images/opt/closure_snap.png" width="110"><br>Snap fit</td><td align="center"><img src="images/opt/closure_slide.png" width="110"><br>Slide</td></tr>
<tr><td align="center"><img src="images/opt/closure_twistlock_rect.png" width="110"><br>TwistLock</td><td align="center"><img src="images/opt/closure_thread_rect.png" width="110"><br>FDM thread</td><td align="center"><img src="images/opt/closure_snap_rect.png" width="110"><br>Snap fit</td><td align="center"><img src="images/opt/closure_slide_rect.png" width="110"><br>Slide</td></tr>
<tr><td align="center"><img src="images/opt/tl_bayonet.png" width="110"><br>Bayonet tabs</td><td align="center"><img src="images/opt/tl_bumplug.png" width="110"><br>BumpLug tabs</td><td align="center"><img src="images/opt/thread_fine.png" width="110"><br>Fine thread</td><td align="center"><img src="images/opt/thread_coarse.png" width="110"><br>Coarse thread</td></tr>
<tr><td align="center"><img src="images/opt/tl_bayonet_rect.png" width="110"><br>Bayonet tabs</td><td align="center"><img src="images/opt/tl_bumplug_rect.png" width="110"><br>BumpLug tabs</td><td align="center"><img src="images/opt/thread_fine_rect.png" width="110"><br>Fine thread</td><td align="center"><img src="images/opt/thread_coarse_rect.png" width="110"><br>Coarse thread</td></tr>
</table>

### Patterns

| Pattern | On the sides | On the lid's top |
|---|---|---|
| **Flutes / Lines** | Straight grooves, up and down | Straight grooves at any angle |
| **Twist** | Slanted grooves (helical on a round container) | |
| **Rings** | Horizontal grooves; on a rectangular container they can run round the rounded corners | Grooves following the lid's outline |
| **Diamond** | Twist grooves both ways | Lines both ways |
| **Knurl** | Flutes crossed by rings; **Rotate knurl 45°** turns them into grooves slanting both ways at 45° | Two sets of lines at 90°; **Rotate knurl 45°** turns the grid 45° from the angle set |
| **Hex** | Honeycomb of hexagonal dimples | Same |
| **Dots** | Round dimples, staggered | Same |
| **Slots** | Upright slots: short and staggered, or full height | Short, or front to back |

- **Pattern on:** Container + Lid, Container only, Lid only, or **Separate** (the lid's sides get their own pattern, pitch and depth).
- **Pitch** and **depth** for the sides and the top; a **margin** keeps a plain band round every pattern.
- **Rectangular sides:** whole grooves only, or run them to the margins.

**On the sides**

<table>
<tr><td align="center"><img src="images/opt/pat_flutes.png" width="110"><br>Flutes</td><td align="center"><img src="images/opt/pat_twist.png" width="110"><br>Twist</td><td align="center"><img src="images/opt/pat_rings.png" width="110"><br>Rings</td><td align="center"><img src="images/opt/pat_diamond.png" width="110"><br>Diamond</td></tr>
<tr><td align="center"><img src="images/opt/pat_knurl.png" width="110"><br>Knurl</td><td align="center"><img src="images/opt/pat_hex.png" width="110"><br>Hex</td><td align="center"><img src="images/opt/pat_dots.png" width="110"><br>Dots</td><td align="center"><img src="images/opt/pat_slots.png" width="110"><br>Slots</td><td align="center"><img src="images/opt/slots_full.png" width="110"><br>Slots, full</td></tr>
<tr><td align="center"><img src="images/opt/pat_flutes_rect.png" width="110"><br>Flutes</td><td align="center"><img src="images/opt/pat_twist_rect.png" width="110"><br>Twist</td><td align="center"><img src="images/opt/pat_rings_rect.png" width="110"><br>Rings</td><td align="center"><img src="images/opt/pat_diamond_rect.png" width="110"><br>Diamond</td></tr>
<tr><td align="center"><img src="images/opt/pat_knurl_rect.png" width="110"><br>Knurl</td><td align="center"><img src="images/opt/pat_hex_rect.png" width="110"><br>Hex</td><td align="center"><img src="images/opt/pat_dots_rect.png" width="110"><br>Dots</td><td align="center"><img src="images/opt/pat_slots_rect.png" width="110"><br>Slots</td><td align="center"><img src="images/opt/slots_full_rect.png" width="110"><br>Slots, full</td></tr>
</table>

**On the lid's top**

<table>
<tr><td align="center"><img src="images/opt/top_lines.png" width="110"><br>Lines</td><td align="center"><img src="images/opt/top_rings.png" width="110"><br>Rings</td><td align="center"><img src="images/opt/top_diamond.png" width="110"><br>Diamond</td><td align="center"><img src="images/opt/top_knurl.png" width="110"><br>Knurl</td></tr>
<tr><td align="center"><img src="images/opt/top_hex.png" width="110"><br>Hex</td><td align="center"><img src="images/opt/top_dots.png" width="110"><br>Dots</td><td align="center"><img src="images/opt/top_slots.png" width="110"><br>Slots</td></tr>
<tr><td align="center"><img src="images/opt/top_lines_rect.png" width="110"><br>Lines</td><td align="center"><img src="images/opt/top_rings_rect.png" width="110"><br>Rings</td><td align="center"><img src="images/opt/top_diamond_rect.png" width="110"><br>Diamond</td><td align="center"><img src="images/opt/top_knurl_rect.png" width="110"><br>Knurl</td></tr>
<tr><td align="center"><img src="images/opt/top_hex_rect.png" width="110"><br>Hex</td><td align="center"><img src="images/opt/top_dots_rect.png" width="110"><br>Dots</td><td align="center"><img src="images/opt/top_slots_rect.png" width="110"><br>Slots</td></tr>
</table>

## Printing

- **Container:** print it standing, as made.
- **Lid, "Beside, ready to print":** TwistLock, thread and snap-fit lids are placed **upside down**, top face on the bed, so the skirt, tabs or thread build upward without supports. A lid top pattern therefore ends up on the bed side: its V grooves and 45° dimples print fine that way, but the lid's top takes the bed's surface finish.
- **Slide lid:** placed the right way up (its 45° edges narrow upward), so a top pattern faces up.
- **Clearance** 0.2 mm is a good start. If a lid is tight, step it up by 0.05; if it's loose, step it down. For a thread it picks the clearance class.

## Good to know

- SolidCraft lets a plugin take 256 steps per run. A very fine pitch on a big container can run out; Container Creator then stops and says to use a bigger pitch.
- Round twist and round diamond are the slowest patterns (swept grooves); round diamond uses a pitch of at least 10 mm. A bigger pitch also makes the live preview quicker.
- A rectangular TwistLock or thread lid is solid outside its round bore, so it's heavy.
- Plugin text is in English: SolidCraft doesn't yet let plugins carry translations.

## Sharing and selling prints

Containers you make with Container Creator are yours to print, share and sell. If you post or sell them, a credit or a link back to this page is appreciated: something like *"Made with [Container Creator](https://github.com/EMAXX620/SolidCraft_Container_Creator) for SolidCraft"*. It isn't required, but it helps other makers find the plugin.

## License

[MIT](LICENSE). See [CHANGELOG.md](CHANGELOG.md) for the version history and [docs/DEVELOPING.md](docs/DEVELOPING.md) for how the plugin is built.
