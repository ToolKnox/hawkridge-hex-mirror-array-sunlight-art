# Hex Mirror Array Sunlight Art

![Hexagonal mirror array with copper-coloured hexagon mirror tiles on a white printed frame](images/cover.jpg)

A printed frame of hexagonal pillars, each topped at its own angle, holds small mirror tiles so that sunlight reflected off the array draws a picture on the ground or on a wall. The heart version uses 37 mirrors and prints in one piece on a 220 mm bed. The full MARRY ME? array uses 169 mirrors and prints in seven sections that glue together. A Python notebook computes the angles, so you can design your own message.

Remix of [3D printed mirror array](https://github.com/bencbartlett/3D-printed-mirror-array) by Ben Bartlett, updated/refurbished for modern use. Print files unchanged.

## Install and build guide

The notebook and photos of the original project are in `source/upstream/` of this repository; the print files are in `print-files/`.

### How it works

Each mirror sits on top of its own hexagonal pillar. The top face of every pillar is tilted so that sunlight hitting its mirror bounces to one chosen spot. Together the spots form a picture: a heart, or the words MARRY ME?. Every mirror sends a sharp spot of light, so the picture is made of small bright patches, like pixels.

The angles are computed by the Python notebook `mirror_array.ipynb` in the repository for one sun direction and one target surface. The print files were made with these settings from the notebook:

- The sun is about 10 degrees off the straight-ahead direction of the array (tilted toward the top edge of the print).
- Ground versions: the picture lands on the ground about 1.17 m (46 in) below the array and about 1.17 m in front of it, on the sun side.
- Wall version: the picture lands on a surface about 1.83 m (6 ft) in front of the array.

You do not need to hit these numbers exactly: the mirror order was chosen so the light paths do not cross, so the picture stays readable over a range of distances and tilts.

### What you need

Everything in the Bill of Material: 1 inch (25 mm) hexagonal glass mirror tiles, thin super glue (cyanoacrylate), PLA and optionally bed adhesive. Tools: a 3D printer with at least a 220 x 220 mm bed, tweezers or a toothpick, a small fan, fine sandpaper. Sunshine.

### Pick a version

| File | Mirrors | Size (mm) | Use |
|---|---|---|---|
| `mirror_array_heart.stl` | 37 | 164 x 180 x 28 | Heart on the ground. Best first build: one print |
| `mirror_array_heart_wall.stl` | 37 | 164 x 180 x 26 | Heart on a wall about 1.8 m away |
| `mirror_array_section0.stl` to `section6.stl` | 169 | 7 parts, each fits 164 x 180 | MARRY ME? on the ground, about 1.2 m wide |
| `mirror_array_single_piece.stl` | 169 | 342 x 386 x 28 | MARRY ME? in one piece, large printers only |
| `hex_prism_grid_single_focus.stl` | 19 | 82 x 88 x 32 | Print test: all pillars aim at one point. Its pillars are smaller than the 1 inch tiles |

Buy at least 37 tiles for a heart and at least 169 for the MARRY ME? array, plus a few spares.

### 1. Print the frame

1. PLA, no supports. The pillar tops decide the mirror angles, so print the top layers fine (0.1 mm or adaptive layer height that is fine near the top). Thicker layers are fine lower down.
2. Warping ruins the angles: a corner that lifts tilts every pillar above it. Use bed adhesive or a thin layer of hairspray, and a slightly lower bed temperature if your corners lift.
3. A 220 x 220 mm printer such as an Ender 3 is enough for the heart and for each MARRY ME? section. The heart takes several hours; the full MARRY ME? array took the original author about a week of printing.
4. Check that the tops of the pillars are flat and clean. Each top has two small raised corner guides (aligners) that locate a tile corner.

### 2. Join the sections (MARRY ME? only)

The array is split in a flower pattern: a centre piece (section 0) and six petals. The seams are only in the flat base, so the pillar angles are not affected.

1. Dry-fit all seven pieces on a flat table.
2. Glue the bases together with super glue. If the last piece is tight, sand its base edge lightly.
3. Let it cure flat.

### 3. Glue the mirrors

1. Put a fan beside the frame blowing across it. Super glue gives off vapour while curing that leaves a haze on nearby mirrors; the airflow carries it away.
2. Start on the side away from the fan and work toward it, row by row.
3. Put a very thin film of glue on a pillar top. Too much glue, or a glue that expands, tilts the tile.
4. Place the tile, push its corner into the two aligner guides, and press it flat for a few seconds.
5. Do not touch the mirror faces; wipe off fingerprints with a soft cloth when the glue has cured.

### 4. Aim it at the sun

1. Go out when the sun is low (morning or late afternoon) and the ground in front of you is flat and fairly light coloured.
2. Hold the array upright at about chest height, mirrors toward the sun, with the top edge of the print (the side the sun direction leans to) up.
3. Look at the ground in front of you, toward the sun: a cluster of light spots appears. Tilt and turn the array slowly until the spots form the picture.
4. Move closer to or farther from the ground, or change the tilt, to sharpen it. For the wall version, aim at a light wall about 1.8 m away.

### Safety

- Never aim the array at people, animals, cars or aircraft, and do not look into the mirrors toward the sun.
- Mirrors that aim at one point concentrate sunlight. The single-focus test print does exactly that: do not leave it or any mirror array lying in the sun unattended near anything that can burn.
- Glass tiles can have sharp edges. Super glue bonds skin in seconds: work carefully.

### 5. Make your own pattern

The notebook generates new print files for any picture.

1. Install Python 3 and Jupyter, then `pip install numpy numpy-stl hexy matplotlib`. The notebook ran on Python 3.13 with numpy 2.5.5, numpy-stl 4.1.4 and hexy 1.4.4 and wrote heart files. `vpython` is only needed for the optional 3D ray view; skip that cell without it.
2. The number of target points must be a hexagonal number: 1, 7, 19, 37, 61, 91, 127, 169 or 217. Each point is one mirror.
3. Enter your points as x, y pairs in millimetres in the target plane, like `coords_heart` in the notebook. The notebook's heart and MARRY ME? examples show how pixel coordinates from an image are shifted and scaled to millimetres.
4. Mirror your x coordinates (multiply by -1) if you project onto the ground as the original MARRY ME? example does, or the text comes out reversed. Always check the plots before printing: the original author nearly printed a mirrored message.
5. Set the target distances (`vertical_distance_default`, `horizontal_distance_default`, `focal_plane_default`) and the sun angle (the 10 degree value inside `build_mirror_array`) for your scene, and call `build_mirror_array(...)` with `use_ground_target=True` for the ground or `False` for a wall. Pass `divider_function=divide_hex_grid_flower` to split a large array into printable sections.
6. Note: the shipped heart files were made with an earlier state of the notebook. Regenerating them gives the same footprint with slightly shorter pillars (about 26.5 mm instead of 28.3 mm); both work the same way.

### Troubleshooting

- **The picture is blurred or stretched:** change the distance to the ground and the tilt; check the base for warping (put it on a flat table and look for rocking).
- **A few spots are missing or out of place:** that tile is tilted by a glue blob or not seated in its aligners. Remove it with a blade and glue it again with less glue.
- **Hazy mirrors:** glue vapour; clean gently with glass cleaner on a cloth, use the fan next time.
- **Sections do not fit:** sand the base edges, never the pillar tops.

## Bill of Material and build guide (PDF)

- **Bill of Material (web page):** [open in the browser](https://toolknox.github.io/hawkridge-hex-mirror-array-sunlight-art/bill-of-material.html) - click straight through to each part.
- More Hawkridge builds: [browse every project with its parts list](https://toolknox.github.io/?utm_source=github&utm_medium=readme&utm_campaign=hex-mirror-array-sunlight-art)
- [Bill of Material (PDF)](docs/Hex%20Mirror%20Array%20Sunlight%20Art%20%28Heart%20and%20Marry%20Me%29%20-%20remix%20-%20Bill%20of%20Material.pdf) - every part to buy, with shop links.
- [Build Guide (PDF)](docs/Hex%20Mirror%20Array%20Sunlight%20Art%20%28Heart%20and%20Marry%20Me%29%20-%20remix%20-%20Build%20Guide.pdf)

## Repository contents

- `print-files/` - the 11 STL files: heart for the ground and for a wall, the single-focus test grid, and the MARRY ME? array as seven sections and as one piece, unchanged from the original.
- `source/upstream/` - the original 3D-printed-mirror-array repository at commit `6b707d05c66a9be151fbdcf4ae923166318fd7a4`: the Python notebook `mirror_array.ipynb` that computes the arrays, the STL files under `stl/`, the photos under `img/`, the equation images of the README under `svgs/`, README and the MIT `LICENSE`.
- `docs/` - this build guide as Markdown and PDF, the Bill of Material PDF, the upstream file manifest with hashes.
- `images/` - cover image.

## Credits and license

Original design, files and photos: Ben Bartlett, 3D printed mirror array - https://github.com/bencbartlett/3D-printed-mirror-array (commit `6b707d05c66a9be151fbdcf4ae923166318fd7a4`).

Licensed under the MIT License - see `LICENSE` (the upstream licence text, (c) 2021 Ben Bartlett, also kept at `source/upstream/LICENSE`).

Changes in this repository: a new build guide (print settings, gluing, aiming, making your own pattern on current Python) and Bill of Material, and the print files collected in `print-files/`. The notebook and model files are unchanged.
