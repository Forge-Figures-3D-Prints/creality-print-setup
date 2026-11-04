<p align="center">
  <img src="assets/logo.png" alt="Forge &amp; Figures" width="110">
</p>

# creality-print-setup

Version-controlled backup of my custom [Creality Print](https://www.crealitycloud.com/software-firmware/creality-print) profiles — printer, filament, and process presets calibrated on my own machines.

Creality Print keeps user presets in an application-support folder that gets wiped or migrated on upgrade, so they live here instead.

## Layout

```
<Printer>/
  Printer Profiles/    machine presets  (bed size, Z offset, kinematics, start/end G-code)
  Filament Profiles/   filament presets (temps, cooling, flow)
  Process Profiles/    print presets    (layer height, walls, infill, supports)
```

| Printer | Printer | Filament | Process |
| --- | --- | --- | --- |
| Creality Hi | — | PLA · PLA (0.2 nozzle) · PETG · ABS | PLA · PETG · ASA · PLA (keyrings, 0.4 and 0.2 nozzle) · PLA (detail text) |
| Creality K1 Max | PLA · PETG · ASA | PLA · PETG · ABS | PLA · PETG · ASA |
| Creality K2 Plus | Purge and wipe (every layer · 5th · 10th · 10th for SA ABS) · wipe only (every layer · 10th) | PLA · PETG · ASA · ABS | PLA · PETG · ASA · PLA (figurines) · ASA (fine detail) |
| Creality Ender-5 Max | — | PLA | PLA |

Process profiles exist at both 0.20mm and 0.16mm, so the counts above are per
layer height — 26 process profiles in total. The specials are the exceptions:
the K2 Plus figurines and fine-detail presets exist at 0.20mm only, and the Hi
keyrings presets at a single layer height each — 0.12mm on the 0.4 nozzle,
0.10mm on the 0.2 — and the Hi detail-text preset at 0.20mm only. The
Ender-5 Max PLA preset also exists at 0.2mm only, because Creality ships no
0.16mm stock preset for that printer to inherit.

The three ABS filament presets were written here, not saved from Creality
Print after calibration. They adapt the K2 Plus ASA cooling to each machine but
haven't been print-tested yet. The same goes for the K1 Max PLA and PETG
filament presets, which carry the Hi's cooling for those materials across
untested. There are no ABS process or printer presets. Use the ASA process
preset for ABS parts.

A folder only appears where a preset was actually saved and calibrated; a dash means there's nothing worth keeping, not that it's missing. The Hi runs fine on the stock machine preset, so it doesn't have one here.

Every preset is JSON exported from Creality Print 7.x. They're diffs, not full configs: each carries an `inherits` field naming the stock Creality preset it's based on and stores only the keys that were changed. That keeps them small and readable, but it also means **the matching stock preset must exist in your Creality Print install** for these to load.

## What's calibrated

Each printer has its profiles at two layer heights, **0.20mm** and **0.16mm**,
carrying identical overrides. The 0.16mm variants inherit Creality's own 0.16mm
stock presets, so its layer-height adjustments — more bottom and top shell
layers, faster bridging and infill — still apply underneath. Only the settings
listed below are overridden.

### Shared quality baseline

Every process preset on every printer carries the same quality baseline. The
standard presets carry all of it. The special presets (Hi keyrings and detail
text, K2 Plus figurines and fine detail) carry it underneath their own
deliberate overrides.

- **Walls** — Arachne walls and a precise outer wall keep thin raised lines as
  walls instead of gap fill. On the 0.4 nozzle the outer wall line width drops
  from 0.42 to 0.38 mm, so the nozzle traces tighter curves and sharper corners
- **Surface** — back seam, monotonic top surface, a wipe before each outer wall
  so the seam starts clean, and slowdown for curled perimeters plus an extra
  perimeter on overhangs so overhang edges stay crisp
- **Travel** — avoid crossing walls, so the nozzle routes around finished
  detail instead of dragging across it and stringing between raised features
- **Infill** — gyroid
- **Supports** — enabled, organic tree (auto) at a 45° threshold, small
  overhangs kept rather than pruned, built from the plate only, 0.5 mm XY
  clearance, and a rectilinear interface at 0.7 mm spacing with a 0.15 mm²
  minimum area
- **Adhesion** — outer-only brim at a 0.13 mm object gap. ASA and ABS presets
  instead use a 15 mm outer-only brim touching the part against warping. The
  raft first layer is 100 % dense and expanded 5 mm, which only applies when a
  raft is turned on per-model

Supports are on and limited to the plate, which keeps upper surfaces unmarked.
The cost is that mid-air overhangs above the model body are left unsupported.
Turn supports off, or turn plate-only off, per-model as needed.

Monotonic tops, the outer-wall wipe, the curled-perimeter slowdown and extra
overhang perimeters came from the K1 Max ASA preset. They were carried to every
other preset here rather than calibrated on each printer, so watch the first
prints on the Hi, K2 Plus and Ender-5 Max.

Speed, acceleration and jerk are left at Creality's stock values in every
standard preset, the K1 Max ASA included. The exceptions are the K2 Plus ASA
fine-detail preset, the Hi keyrings and detail-text presets, and the Hi
`ASA or ABS` preset, which slow walls and infill deliberately. Use the 0.16mm
variants for the finest relief work.

What stays per-printer or per-material:

- **Support Z gap** — 0.23 mm on the Hi and K1 Max (the K1 Max ASA keeps its
  calibrated 0.21 mm), 0.25 mm on the K2 Plus, and stock on the uncalibrated
  Ender-5 Max
- **First layer** — 0.28 mm on the large-bed K2 Plus and Ender-5 Max, stock
  0.2 mm on the Hi and K1 Max
- **Strength** — wall counts, shell layers and infill density, which vary by
  material

### Creality Hi

Process presets inherit `0.20mm Standard @Creality Hi 0.4 nozzle` and carry
the shared baseline, leaving line widths other than the outer wall at stock.
All share the 0.23 mm support Z gap, so supports release cleanly on any
material.

- **PLA** — 3 walls. The 0.20mm preset also uses 3 top and bottom support
  interface layers
- **PETG** — 3 walls
- **ASA** — 6 walls and 40 % infill for strength
- **ASA or ABS** — 0.20mm only. 3 walls, 12 % infill, a 0.28 mm first layer at
  25 mm/s (45 mm/s infill), the first 3 layers slowed, and slower walls and
  infill: 100 mm/s outer wall at 3000 mm/s², 150 mm/s inner walls and solid
  infill, 180 mm/s sparse infill, 120 mm/s gap fill and 100 mm/s top surface

- **PLA (keyrings)** — 0.12mm only, inheriting `0.12mm Standard @Creality Hi
  0.4 nozzle`, for flat keyrings carrying small raised text. It departs from
  the shared baseline where keyrings need it: supports stay at the stock off,
  there's no raft first layer, and it's the one Hi preset that slows down —
  60 mm/s outer wall against stock 150, 120 mm/s inner walls against 350,
  150 mm/s infill and solid infill, 100 mm/s top surface and gap fill.
  Perimeters under 6 mm, which covers most letters, drop to 30 mm/s. Line
  widths follow the K2 Plus ASA fine-detail preset — 0.36 mm outer wall and top
  surface, 0.4 mm inner — with the minimum bead width at 62.5 % and the minimum
  feature size at 15 % (stock 25 %) so Arachne keeps thin strokes and serifs
  rather than dropping them. Top surfaces are ironed, which flattens both the
  background face and the tops of the letters; set ironing back to none if
  letter edges start to blob. It keeps 3 walls for a strong ring hole, gyroid
  infill, the back seam, avoid-crossing-walls and the outer-only brim at a
  0.13 mm gap. Acceleration, jerk, the 0.2 mm first layer and elephant foot
  compensation stay stock. Written here rather than saved after calibration,
  so it hasn't been print-tested yet.
- **PLA (keyrings, 0.2 nozzle)** — the same idea on the 0.2 mm nozzle, for text
  too small for the 0.4. It inherits `0.1mm Standard @Creality Hi 0.2 nozzle`,
  which is already slow (100 mm/s outer wall) with 0.22 mm lines, 4 walls and
  7 top layers. Pair it with `Generic PLA @Creality Hi 0.2 nozzle -
  Calibrated`, whose 1 mm³/s limit caps every feature near 45 mm/s anyway. On
  top it slows the outer wall to 40 mm/s and perimeters under 6 mm to 20 mm/s,
  and carries the same Arachne walls, 62.5 % bead and 15 % feature minimums,
  top ironing (spacing tightened to 0.1 mm for the narrower line), gyroid infill,
  back seam, avoid-crossing-walls and outer-only brim at 0.13 mm. The first
  layer goes from stock 0.1 mm to 0.15 mm, because a 0.1 mm first layer on the
  open-frame Hi leaves almost no tolerance for an uneven plate. Line widths and
  wall count stay stock. Also untested.
- **PLA (detail text)** — 0.20mm only, built from the saved Creality Print
  copy of the 0.20mm PLA preset, for small text and fine lettering, above all
  text that sits on the first layer. That app copy has moved on from the one
  backed up here. It uses a 10 mm brim touching the part, adaptive cubic infill,
  hybrid tree supports with 3 top and bottom interface layers, and the stock
  support Z gap. Supports are not limited to the plate. The detail-text preset
  keeps all of that.
  The other Hi presets leave three stock first-layer values that damage thin
  strokes: 0.15 mm elephant foot compensation shrinks every first-layer outline
  by that much on each side, a 0.5 mm first-layer line is too wide for them, and
  an 85 % first-layer minimum bead drops anything under ~0.43 mm. Together
  these broke strokes apart and gave jagged letter edges. This preset turns
  elephant foot compensation off, prints the first layer at 0.42 mm lines with
  a 62.5 % minimum bead, and slows it to 30 mm/s (40 mm/s infill). Above the
  first layer it borrows from the keyrings preset — 62.5 % bead and 15 % feature
  minimums, 0.36 mm outer wall and top surface, 0.4 mm inner, 60 / 120 /
  150 mm/s walls and infill, 100 mm/s top surface and gap fill, 30 mm/s
  perimeters under 6 mm. Outer-wall acceleration drops from 5000 to 2000 for
  sharper corners. The wall transition filter margin goes from 25 % to 40 %, so
  Arachne changes bead count less often along a stroke. That removes the
  notches it leaves at each change. Without elephant foot compensation the first
  layer of a large part may flare slightly. Written here rather than calibrated,
  so it is untested.

The filament preset `Generic PETG @Creality Hi 0.4 nozzle - Calibrated` turns cooling right down: 20–30 % fan, off entirely for the first 5 layers, no fan stop/start smoothing. That's what keeps layer adhesion and stops warping on PETG.

`Generic PLA @Creality Hi 0.4 nozzle - Calibrated` eases cooling off rather than
killing it: 40 % minimum fan reaching full by layer 10, off for the first 5
layers, overhangs at 75 % instead of 100 %, and the epoxy-resin-plate first
layer at 65 °C. This is the preset the K2 Plus PLA one was derived from.

`Generic PLA @Creality Hi 0.2 nozzle - Calibrated` carries that same cooling
and 65 °C plate onto the 0.2 mm nozzle. Creality ships no Generic PLA for the
Hi's 0.2 mm nozzle, so it inherits `CR-PLA @Creality Hi 0.2 nozzle` and relabels
the vendor as Generic. That base supplies the small-nozzle tuning: a 1 mm³/s
volumetric limit, 0.95 flow, pressure advance on, and layer-time slowdown at
14 s down to 10 mm/s. Keep an eye on the fan-off first 5 layers. At the 0.1 mm
or finer layers a 0.2 mm nozzle runs, that's only about half the height it
covers on the 0.4. It needs the `Creality Hi 0.2 nozzle` printer added in
Creality Print to show up, and it was written here rather than calibrated, so
it hasn't been print-tested yet.

`Generic ABS @Creality Hi 0.4 nozzle - Calibrated` takes the K2 Plus ASA
cooling: 0–25 % fan instead of stock 40–70 %, off for the first 5 layers and
reaching its ceiling by layer 5, and overhangs at 35 % rather than 80 %. Stock
Hi ABS already has fan stop/start smoothing off. The epoxy-resin-plate first
layer is 95 °C, the Hi's usual 5 °C over stock. The Hi has no air filtration,
so the ASA preset's exhaust and filtration settings are left out. The Hi is also
the only open-frame printer of the three, so it is the most prone to ABS warping.

### Creality K1 Max

The printer presets exist **only to carry a per-material Z offset** — everything else is identical to the stock `Creality K1 Max 0.4 nozzle`:

| Preset | Z offset |
| --- | --- |
| `- PLA` | 0.05 mm |
| `- PETG` | 0.175 mm |
| `- ASA` | 0.7 mm |

Pick the printer preset matching your filament, or first layers will be squashed
or lifted.

All three declare a 300 × 295 mm printable area rather than the nominal
300 × 300. The strip beyond Y = 295 is already listed as excluded on the stock
preset, so trimming the printable area keeps the slicer from placing parts
where they cannot be printed.

Process presets inherit `0.20mm Standard @Creality K1 Max 0.4 nozzle`, all at 3 walls with the shared baseline and the 0.23 mm support Z gap — except ASA:

- **PLA** — 5 bottom shell layers
- **PETG** — nothing beyond the shared baseline
- **ASA** — the heavily tuned one, and the source of the baseline's surface extras. 4 walls, 25 % infill, a 0.21 mm support Z gap, elephant foot and XY hole compensation. Speed, acceleration and jerk are stock like every other profile; its former hand-tuned ladder (120 mm/s outer wall at 2500, a 30 mm/s first layer at 500, 40 / 25 / 20 mm/s overhangs, 400 mm/s travel) is recoverable from commit `fd470b1` if ASA first layers or overhangs suffer without it

`Generic PLA @Creality K1 Max 0.4 nozzle - Calibrated` carries the Hi's PLA
cooling unchanged: 40 % minimum fan reaching full by layer 10, off for the first
5 layers, and overhangs at 75 % instead of stock 100 %. Those are absolute
percentages, so they move across machines untouched, and the fan ceiling is left
at the stock 100 %.

Its first-layer plate bump is the one value that could not be translated
literally. The Hi and K2 Plus presets both bump
`epoxy_resin_plate_temp_initial_layer`, but the K1 Max has no epoxy-resin plate
— stock reports it as 0 °C on both PLA and ABS. Its three real plate types
(hot, textured and cool) all sit at 50 °C stock for PLA, so the +5 °C goes on
the textured plate, the one the K1 Max ships with, at 55 °C. Swap the key to
`hot_plate_temp_initial_layer` or `cool_plate_temp_initial_layer` if you print
PLA on a different sheet; the value is 55 either way. Like the other PLA
presets it leaves air filtration alone.

`Generic PETG @Creality K1 Max 0.4 nozzle - Calibrated` is the Hi PETG preset
moved across, the same way the K2 Plus one was: 20–30 % fan against stock
40–90 %, off for the first 5 layers and at its ceiling by layer 5, and no fan
stop/start smoothing. Those fan figures are absolute percentages, so they
transfer unchanged, and overhangs are left at the stock 100 %, as on the Hi.

Its first-layer bump goes on the textured plate at 75 °C, following the Hi's
+5 °C over stock rather than its literal 85 °C, since the K1 Max starts from
70 °C there. Unlike PLA and ABS the K1 Max does report an epoxy-resin plate for
PETG, at the same 70 °C, but the bump goes on the textured plate anyway — that
is the sheet the machine ships with. Swap the key to
`epoxy_resin_plate_temp_initial_layer` or `hot_plate_temp_initial_layer` if you
print PETG on a different sheet; both sit at 70 °C stock too, so the value is 75
on any of the three. The cool plate is the odd one out, at 60 °C stock, so use
65 in `cool_plate_temp_initial_layer` there. Like the other PETG presets it
leaves air filtration alone. PETG already has its own printer preset for the
0.175 mm Z offset and process presets at both layer heights, so this completes
the set.

`Generic ABS @Creality K1 Max 0.4 nozzle - Calibrated` carries the K2 Plus ASA
regime unchanged: 0–25 % part cooling instead of stock 10–60 %, off for the
first 5 layers and at its ceiling by layer 5, no fan stop/start smoothing, and
overhangs at 35 % rather than 80 %. Air filtration is on, with the exhaust fan
at 20 % while printing and 100 % once finished. Plate temperature stays at the
stock 100 °C, the K1 Max bed's maximum, so it has no first-layer bump. There's
no ABS printer preset, so ABS has no Z offset of its own yet.

### Creality K2 Plus

Process presets inherit `0.20mm Standard @Creality K2 Plus 0.4 nozzle`, all at
3 walls with the shared baseline and the 0.25 mm support Z gap.

Six printer presets exist to stop ASA clogging the nozzle on long prints, and
they worked: ASA had been failing at random points hours in, and stopped once
this was in use. Each is identical to the stock `Creality K2 Plus 0.4 nozzle`
apart from layer-change G-code that parks at the rear chute, purges, runs the
part fan flat out to harden the blob, wipes on the silicone strip and returns.

They differ mainly in how often that runs, so the cost can be dialled back on
prints that don't need it every layer:

| Preset suffix | Runs | Purge | Per 500 layers |
| --- | --- | --- | --- |
| `- Purge and Wipe Nozzle After Each Layer` | every layer but the first | 20 mm | ~30 g, ~2.5 h |
| `- Purge & Wipe Nozzle Every 5th Layer` | every 5th layer | 20 mm | ~6 g, ~30 min |
| `- Purge & Wipe Nozzle Every 10th Layer` | every 10th layer | 20 mm | ~3 g, ~15 min |
| `- Purge & Wipe Nozzle Every 10th Layer — SA Filament ABS` | every 10th layer | 20 mm | ~3 g, ~15 min |
| `- Wipe Nozzle Only` | every layer but the first | none | no filament, ~35 min |
| `- Wipe Nozzle Only At Every 10th Layer` | every 10th layer | none | no filament, ~4 min |

The purge is 18 mm of bulk at F210 followed by a 2 mm tail at F60. The bulk is
heavy enough that the blob's own weight carries it down into the chute; the slow
tail leaves a drooping strand that anchors there, rather than one that springs
back up with the nozzle. The part fan then runs flat out for 8 s to harden it
before the wipe. Wipe-only skips all of that and just cleans the tip.

The `SA Filament ABS` preset is the `Every 10th Layer` one with a 0.1 mm
Z offset, for SA Filament ABS.

The time and filament figures are worked out from the G-code, not measured —
roughly 18 s per purge-and-wipe, on 1.75 mm PLA.

The moves are not hand-written, and shouldn't be. The chute sits beyond the
firmware's Y limit — the toolhead maximum is Y 352, the wiper is at Y 374–378 —
so ordinary moves there fail with "y-axis coordinate out of range". The preset
calls the firmware's own commands instead: `box_go_to_extrude_pos`,
`box_nozzle_clean` and `box_move_to_safe_pos` know the positions from the
printer's `box.cfg` and handle the limit themselves. They are bracketed by
`box_save_fan` / `box_restore_fan`, so the cooling blast doesn't leave part
cooling stuck at full — slicer G-code can't read the current fan speed, and
Creality Print doesn't re-emit it each layer. `box_nozzle_clean` only wipes; the
cooling is ours.

Two things to preserve when editing it:

- **Keep the commands lowercase.** Creality Print rewrites `BOX_NOZZLE_CLEAN` to
  `BOX_NOLE_CLEAN` in its output, stripping the `ZZ` while parsing Z
  coordinates. Klipper ignores case, so lowercase passes through and still runs.
- **Leave `retraction_length[0]` alone.** The layer change retracts before this
  G-code runs, so the block pushes that back out before purging and pulls the
  same amount back after — 1.2 mm on PLA, 0.8 mm on ASA, followed from the
  filament preset. Only the `+ 18`, and the 2 mm tail after it, are the purge.

Every K2 Plus process preset, figurines included, prints a 0.28 mm first layer
instead of the stock 0.2 mm, for better grip and more tolerance of an uneven
plate across its large bed. The Hi and K1 Max stay at the stock 0.2 mm, apart
from the Hi `ASA or ABS` preset.

- **PLA** — nothing beyond the shared baseline
- **PETG** — identical to the PLA pair: PETG needs no process tuning of its
  own, only its own cooling
- **ASA** — 5 interface top layers, plus the shared ASA brim.
- **PLA (figurines)** — 0.20mm only. It replaces an earlier miniatures preset
  (still in git history) and starts from the same place — 5 % adaptive cubic
  infill, hybrid tree supports — but aims at a clean support interface rather
  than the least possible contact. Where the miniatures preset dropped to a 25°
  threshold and supported critical regions only, this one sits at 45° with the
  interface fully specified: 3 top layers, 0.7 mm rectilinear spacing, a
  0.15 mm² minimum interface area and a 0.5 mm XY gap to the part. Branches are
  single-walled, 5 mm across at 10 mm spacing over a rectilinear-grid base, and
  small overhangs are supported rather than skipped. Elsewhere it forces the
  seam to the back, adds an outer-only brim with a 0.13 mm object gap, and
  carries the shared 100 % raft first layer, expanded 5 mm.
  Outer walls are precise at 0.38 mm line width, with crossing walls reduced.
- **ASA (fine detail)** — 0.20mm only, derived from the 0.12mm Fine Detail
  preset by dropping its layer-height overrides. It is the one profile that
  leaves Creality's stock speeds behind: a 60 mm/s outer wall against stock 200,
  120 mm/s inner walls against 300, and 150 mm/s across infill, solid infill,
  top surface and gap fill. Small perimeters under 6 mm slow to 30 mm/s, and the
  first layer runs 40 mm/s for both walls and infill. Line widths go narrower
  than the shared fine-detail baseline — 0.36 mm outer wall and top surface,
  0.4 mm inner — with the minimum bead width down to 62.5 % of the nozzle so
  Arachne keeps thinner features as walls. Elephant foot compensation is off,
  infill is adaptive cubic, and the brim is 15 mm outer-only touching the part.
  Acceleration and jerk stay stock. Bottom shell layers go back to the stock 3:
  at 0.20 mm over a 0.28 mm first layer that reaches the same ~0.68 mm floor the
  0.12mm preset built from 4.

These carry the shared baseline above, but its values were measured on the Hi
rather than on a K2 Plus, so they are a starting point rather than proven.

The filament preset `Generic PLA @Creality K2 Plus 0.4 nozzle - Calibrated`
carries the same cooling regime as the Hi's PLA preset — 40 % minimum fan
ramping to full by layer 10, fan off for the first 5 layers, overhangs at 75 %
rather than 100 %. Those are absolute fan values, so they transfer between
machines unchanged. The epoxy-resin-plate first layer is 45 °C, following the
Hi's +5 °C over stock rather than its literal 65 °C, since the K2 Plus starts
from a 40 °C stock value for that plate. The K2 Plus's extra cooling hardware —
auxiliary fan, chamber temperature control, the special-area CDS fan — is left
at stock.

`Generic PETG @Creality K2 Plus 0.4 nozzle - Calibrated` is the Hi PETG preset
moved across: 20–30 % fan against stock 40–80 %, off for the first 5 layers and
at its ceiling by layer 5, and no fan stop/start smoothing. Those fan figures are
absolute percentages, so they transfer unchanged. The epoxy-resin-plate first
layer is 65 °C, following the Hi's +5 °C over stock rather than its literal
85 °C, since the K2 Plus starts from a 60 °C stock value for that plate. Set
`textured_plate_temp_initial_layer` to 75 instead if you run PETG on the
textured plate, as the K2 Plus ASA and ABS presets do. Like the PLA preset it
leaves the K2 Plus's auxiliary fan, chamber control and CDS fan at stock, and
does not touch air filtration.

`Generic ASA @Creality K2 Plus 0.4 nozzle - Calibrated` takes the Hi PETG
approach further and all but kills part cooling: 0–25 % fan instead of stock
10–80 %, off for the first 5 layers and reaching its ceiling by layer 5, no fan
stop/start smoothing, and overhangs at 35 % rather than 80 %. The fan-cooling
layer time drops from 40 s to 30 s so the fan kicks in less often on small
layers. The textured-plate first layer is 95 °C, 5 °C over stock. Unlike the PLA
preset it does touch the enclosure: air filtration is on, and the exhaust fan
runs at 20 % during the print instead of 60 %, to keep the chamber warm, then
100 % instead of 80 % once it finishes to clear the fumes. Chamber temperature
itself stays at the stock 50 °C.

`Generic ABS @Creality K2 Plus 0.4 nozzle - Calibrated` is that ASA preset
applied to ABS. It has the same 0–25 % fan (stock 10–60 %), fan-off first 5
layers, no stop/start smoothing, 35 % overhangs, air filtration, and 20 % / 100 %
exhaust. The textured-plate first layer is 105 °C, again 5 °C over stock, which
the K2 Plus bed can reach. The fan-cooling layer time isn't overridden because
stock ABS already uses the 30 s the ASA preset sets. Chamber temperature stays
at the stock 50 °C.

### Creality Ender-5 Max

The PLA process preset is the K2 Plus 0.20mm PLA preset moved across
unchanged, retargeted to inherit `0.2mm Standard @Creality Ender-5 Max 0.4
nozzle`. Creality spells that stock preset `0.2mm` rather than `0.20mm`, so the
calibrated preset keeps the same spelling. It carries the shared baseline above
and nothing else, including the K2 Plus's 0.28 mm first layer, which suits the
Ender-5 Max's 400 × 400 mm bed for the same reason. It leaves the support Z gap at
the stock 0.2 mm until the printer is calibrated. Wall count is 3 against stock 2.

The stock Ender-5 Max preset differs from the K2 Plus one underneath, and those
differences still apply: 3000 mm/s² wall acceleration against 5000, a 0.55 mm
first-layer line against 0.5, 80 mm/s first-layer infill against 105, and
180 mm/s top surface against 200. The preset was written here rather than
calibrated, so it hasn't been print-tested yet.

There's no 0.16mm variant, because Creality ships no 0.16mm stock preset for
the Ender-5 Max. There's no Ender-5 Max printer preset in the repo yet.

`Generic PLA @Creality Ender-5 Max 0.4 nozzle - Calibrated` was saved from
Creality Print, not written here. It uses the same PLA cooling as the Hi, K1 Max
and K2 Plus presets: 40 % minimum fan reaching full by layer 10 (stock is 100 %
from the start), off for the first 5 layers instead of 1, and overhangs at 75 %
instead of 100 %. The epoxy-resin-plate first layer is 60 °C, 5 °C over stock.
That is the plate the Ender-5 Max ships with, so the bump goes there rather than
on the textured plate. It is the one PLA preset that also changes the layer-time
slowdown: printing slows on layers faster than 10 s, against a stock 12 s.

## Keeping in sync with Creality Print

The repo is the source of truth. `tools/sync.py` moves presets between here and
the installed app, finding the app folder itself so it works on any machine.

```bash
tools/sync.py status     # compare, change nothing
tools/sync.py export     # Creality Print -> repo, after calibrating
tools/sync.py import     # repo -> Creality Print, on a new machine
```

Add `-n` to any of them to see what would happen without writing. Restart
Creality Print after an `import`. If you have several accounts or app versions,
pass `--account <id>` or `--app <path>`. Account folders containing no presets
— Creality Print leaves them behind holding only sync bookkeeping — are skipped
rather than offered as a choice.

After an `export`, review with `git diff` and commit. After an `import`, the
restored presets have no `.info` sidecar, so Creality Print treats them as
local-only until you next edit and save each one.

### Testing the sync

```bash
python3 tools/test_sync.py
```

13 tests covering both directions, run against a synthetic Creality Print
install in a temp directory. Nothing reads or writes your real preset folder,
so it is safe to run any time. They cover the things that would quietly lose a
profile: filename-vs-internal-name identity, round-trip fidelity, export not
duplicating a renamed file, machine-bound keys never reaching the repo, `.bak`
backups before an overwrite, `--dry-run` writing nothing, `.syncignore`
behaviour, printer routing, and full-vs-minimal shapes comparing equal.

**What this cannot prove** is that Creality Print itself accepts a restored
preset — the tests exercise the script, not the slicer. Restored presets have no
`.info` sidecar, and only the real app can confirm it takes them anyway. To
check that end to end, with a preset already committed here so nothing is at
risk:

1. Quit Creality Print.
2. Move one preset's `.json` and `.info` out of the app's `process/` folder.
3. Run `tools/sync.py import`.
4. Start Creality Print and confirm the preset appears in the process dropdown
   with its settings intact.

If it does, a restore onto a new machine works. Do this once after a Creality
Print major upgrade, since the preset format is versioned.

### Choosing what gets backed up

This repo curates the 0.20mm and 0.16mm calibrated profiles, plus the odd 0.12mm special. Other layer heights and
one-off experiments stay in Creality Print on purpose, and most have since been
deleted there. `.syncignore` keeps them from being picked up again, as globs
matched against a preset's internal name:

```
0.24mm *        # every 0.24mm profile, including ones not made yet
PLA+            # filament preset for an Ender-3 V3, a printer not covered here
```

`export` skips anything matching, and `status` lists them under "ignored" so you
can still see what exists in the app but isn't backed up. A preset already
committed here keeps being synced even if a pattern would match it — the ignore
list decides what to *start* tracking, and never drops what you already keep.

### Doing it by hand

Without the script: import a `.json` through the config import option in
Creality Print's File menu, or copy files straight into the preset folder and
restart. Where a printer preset exists (K1 Max), import it first — the process
presets bind to it and won't appear otherwise.

```
macOS    ~/Library/Application Support/Creality/Creality Print/<version>/user/<account-id>/
Windows  %APPDATA%\Creality\Creality Print\<version>\user\<account-id>\

    machine/  <- Printer Profiles      filament/ <- Filament Profiles
    process/  <- Process Profiles
```

Presets saved while signed out land under `user/default/` instead of an account id.

### What the script has to reconcile

A preset's identity is its internal `name` field, never its filename. Filenames
here happen to match, but nothing relies on it: rename a `.json` and it still
restores to the right preset, while editing the `name` inside makes it a
different preset.

Presets exist in two shapes, and the repo contains both:

- **minimal** — what Creality Print writes to disk: only the keys you changed,
  on top of an `inherits` reference to a stock preset
- **full** — what the app's own Export function writes: the entire resolved
  configuration, roughly 140 keys

A full export cannot be reconstructed offline. It contains defaults compiled
into the application binary (`curr_bed_type`, `nozzle_height` and about 26
others) that appear in no file on disk. So the script never converts between
the shapes: it keeps whichever one a preset already uses, and compares presets
by the settings they actually override rather than key by key. `status` reports
"same settings, stored differently" when the two sides hold different shapes of
an identical preset.

Machine-bound keys are stripped on the way in — `printer_select_mac` is a
specific printer's MAC address, and the `.info` sidecars hold account ids and
sync state. None of that belongs in a portable repo.

### Naming

Each printer's three process presets are suffixed `(PLA)`, `(PETG)` and `(ASA)`,
in Creality Print as well as here. Creality Print's own default is an unsuffixed
`- Calibrated`, which leaves the material implicit and reads as a fourth,
mystery profile in the dropdown; the explicit suffix avoids picking the wrong
one. Rename in the app and re-export, rather than editing the `name` field here,
so both sides keep matching.

## License

MIT — see [LICENSE](LICENSE). Take the profiles, the sync script, or both, and
do what you like with them. They're offered as-is: a preset that suits our
machines and our filament may still want a test print on yours.
