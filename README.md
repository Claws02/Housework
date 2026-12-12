# House Designer

A browser-based 2D/3D home designer (Three.js, no build step). It comes with two houses:
- **Dream House (draft 1)**: a coastal Cape-style shingle house designed from `dream-house/BRIEF.md`
  (5 bed, 3½ bath, basement theater and gym, pool, hot tub and a fenced yard).
- **191 Webster St, Marshfield MA**: basement, 1st and 2nd floors, attached garage, decks and
  yard, laid out from the listing floor plan and furnished to match the listing photos. It's the real-world reference.

Where things stand and what's next: [`docs/STATUS.md`](docs/STATUS.md). What was done: [`docs/LOG.md`](docs/LOG.md).

Serve the folder with any static server (`python3 -m http.server`) and open `index.html`.
Add `?view=3d` to the URL to open straight into 3D, and `?house=dream` or `?house=191` to open that house.

## Online (GitHub Pages)
The built site is published from the `gh-pages` branch: **https://claws02.github.io/Housework/**
(landing page → listing tour or designer). To update it after changes: `tools/deploy-pages.sh`
(builds `site/` and force-pushes it to `gh-pages`). One-time setup: repo Settings → Pages → Deploy from a branch →
`gh-pages` / root.

## Using it
- **Floors**: tabs at the top right switch the level you're editing. The level below shows as a dashed ghost.
- **2D Plan**: draw rooms (R) and walls (W), select (V) and erase (E). Drag a wall to move it, or drag its
  end dots to reshape it; corners that share a point move together. Doors and windows snap onto walls and cut them in 3D.
- **3D View**: orbit with drag, pan with right-drag or two fingers. Tap anything to select it, and drag a selected item to move it.
  **Show** filters levels (All / B / 1 / 2). **Roof**, **Ceilings** and **Cutaway** toggle what's drawn.
  **Walk** drops you in as a little character on the front walk.
  **🌅 Morning / ☀ Day / 🌇 Evening / 🌙 Night** sets the sun and sky (morning sun comes from plan +x, midday from the rear, evening from −x). **💡 Lights** switches the house fixtures (on by default in the evening and at night).
  **✨ Low / Medium / High** trades looks for speed: ambient occlusion, bloom, more lamp lights and sharper shadows at higher levels.
  It defaults to Medium on phones and High on desktops, and remembers your choice.
- **Walk-through**: on a phone or tablet, put your left thumb anywhere in the bottom-left to get a joystick
  (push it all the way to run) and swipe anywhere else to look around. On a desktop, use WASD or the arrows, drag to look,
  hold Shift to run, and scroll to zoom. Doorways and stairs work, while walls and big furniture block you. Floors above you
  hide while you're indoors. **👁 First person / 🧍 Third person** switches the camera (or press V), **Shirt** changes
  your color, and **✕ Exit** (or Esc) leaves.
- **Properties**: size, elevation, rotation and colors for items. Floor finish, wall paint or finish,
  ceiling and outdoor flags for rooms. Height, thickness, exterior flag and a finish per side for walls (A/B, with flip and split).
  Eave, ridge, overhang and color for roofs.
- `,` and `.` rotate the selection 15°. Arrow keys nudge it. Ctrl+Z / Ctrl+Y undo and redo. Ctrl+D duplicates.
- 🏡 loads either house. 💾 / 📂 save and load JSON. 📷 exports the plan or the 3D view as PNG.

## Listing tours (for realtors)
`tour.html` is a view-only 3D tour for buyers: orbit, floor-by-floor dollhouse, walk-through, time of day,
and a **Furnished / Unfurnished** switch that hides staging and keeps what sells with the house (cabinets,
appliances, built-ins, fixtures). In the designer, each item has a **Sells with the house** checkbox to override that.
- Branded link: `tour.html?l=<id>` (agent card + "Made by CLAWEngineering").
- Unbranded MLS link: `tour.html?l=<id>&mls=1` (no agent, no credit).
- Listings live in `listings/` (see `listings/README.md`). `node tools/build-site.mjs` builds `site/`, a folder
  to upload to any static host.

**Walk lenses.** The walk-through has three lenses (🔭 button, or ⚙ in the tour): Natural (90° across), Wide
(100°, the default) and Photo lens (115°, close to how listing photos are shot, which is why rooms in listing photos
look roomier than in person). On a portrait phone the view is capped vertically, so it's narrower across; turning the
phone sideways shows the most. The tour also lets the viewer set their own height.

## Look & lighting
- **Tone mapping:** AgX (softer, more photographic than ACES), with exposure lifted to listing-photo brightness.
- **Indoors:** a real photographed interior (CC0 Poly Haven HDRI, `assets/hdri/`) lights the rooms and fills reflections,
  and the windows nearest you become soft area lights, so daylight pools in from outside.
- **Outdoors:** the physical sky matches the sun; leaf-card trees and shrubs (`models_nature.js`) and a patchy lawn.
- **Material textures:** `python3 tools/make_textures.py` generates the house's own seamless texture sets (oak floor,
  furniture wood, butcher block, clapboard, cedar shakes, roof shingles, brick, ledgestone, quartz, porcelain and
  subway tile, carpet, linen, leather, deck, concrete, asphalt, gravel, lawn) with colour, normal and roughness maps at
  real-world scale into `assets/tex/` (~6 MB). They're listed in `assets/tex/manifest.json` and replace the small
  in-browser textures, tinted to whatever finish colour you pick.
- **Photo textures (optional):** `python3 tools/fetch_textures.py` downloads CC0 Poly Haven texture sets into
  `assets/tex/` and lists them in `assets/tex/manifest.json`. Any texture named there (oak floors, siding, roof,
  lawn, counters, fabric…) replaces the generated one, tinted to the colour you pick; with an empty manifest the
  app uses the generated textures. The script needs network access to `api.polyhaven.com` and `dl.polyhaven.org`.

## Code map
| File | What it does |
|---|---|
| `app.js` | State (floors, site, view), history, panels, palette, persistence |
| `editor2d.js` | Canvas floor-plan editor |
| `viewer3d.js` | Scene build: floors, walls with openings, gable/dormer roofs, ground, picking, walk mode |
| `walker.js` | Walk-through controller: joystick and look input, collision, stairs and floors, third- and first-person cameras |
| `character.js` | The walking character model and its walk/run animation |
| `lighting.js` | Physical sky, sun and time of day, sky-lit reflections, indoor fill, pooled fixture lights, and the AO/bloom render pipeline with quality levels |
| `models_kl.js` | Kitchen & living room set matched to the listing photos: plush slipcovered sectional, tufted recliner, stone fireplace, dressed built-ins, shaker cabinets, appliances, stools, dome pendant, recessed cans, curtains, roman shade and counter decor |
| `models3d.js` | ~80 procedural furniture and fixture builders, sized from each item's width/depth/height |
| `textures.js` | Procedural canvas textures (oak, tile, siding, shingles, brick, stone, …) and finish catalogs |
| `furniture.js` | Catalog: dimensions, default colors, model key, wall-opening and mount flags |
| `models_nature.js` | Leaf-card trees, pines and shrubs (alpha-tested leaf clusters with leafy shadows) |
| `models_dream.js` | Dream-house set: privacy fence, pool, hot tub, heat pumps, generator, EV charger, home battery, mudroom lockers, litter-box cabinet, pantry shelving, ceiling beams, theater (screen, projector, speakers) and gym gear |
| `tour.html`, `tour.js`, `tour.css` | The view-only listing tour |
| `house191.js` | The 191 Webster St preset |
| `houseDream.js` | The Dream House preset (draft 1) |

**Real-world scale.** Everything is in feet. In the preset, each room's clear interior (wall face to wall face) matches
the listing, with 6″ exterior walls, 4½″ partitions and a 9.6″ foundation. The walk-through camera is set for a
5′10″ person (eyes at 5′5½″) and walks at 3 mph (jogs at 6 mph at the joystick's rim or with Shift). The default Wide lens
is 100° across in landscape and about 72° in portrait, where the vertical is capped at 115°. Oak boards are 7″ wide.
Doors are 6′8″, counters 36″ and ceilings 8′.

**Layout check.** `node tools/audit.mjs` (191 Webster), `node tools/audit.mjs dream`, or `node tools/audit.mjs saved-house.json` checks every item for overlaps,
cutting into walls, blocking a doorway (2′6″ clear path; 1′ for closet doors), standing in front of windows, and catalog sizes
against real-world standards. Run it after editing the preset; it exits non-zero when it finds problems.
It also prints **designer clearance guidelines** as advice (not errors): 36″ walking paths from the entry to every door,
16–18″ from seats to a coffee table or ottoman, a 42″ kitchen work aisle, 30″ beside and at the foot of beds, and 24″ in front of toilets.

Dimensions are in feet. Plan +x is left → right and plan +y is rear → street. An item's front faces plan +y at
rotation 0. The preset is approximate: the listing plan gives room sizes, not wall-to-wall positions.
