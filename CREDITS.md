# Credits and licences

Everything in this build is either made for it or used under the licence listed here.

| What | From | Licence |
|---|---|---|
| Human body base for the knight, the monk, the giant and the Undercroft's dead (reshaped, re-sculpted, dressed) | MakeHuman base mesh and targets, makehumancommunity.org | CC0 1.0 |
| Raw motion behind the knight's run, walk, idle, swings, roll, fall and get-up, and the monk's own run, walk, guard, strikes, kick and dodge, from boxing and martial arts recordings (retargeted, re-timed and cleaned) | Carnegie Mellon University Graphics Lab Motion Capture Database, mocap.cs.cmu.edu, created with funding from NSF EIA-0196217; BVH conversion by B. Hahne, cgspeed | Free for use in commercial products; the motion data may not be resold on its own |
| Earth scans: Brown Mud Rocks 01, Forest Leaves 03 (recoloured, repacked) | Poly Haven, polyhaven.com | CC0 1.0 |
| Real-time 3D library | three.js r180, threejs.org | MIT |
| Texture decoding | Basis Universal transcoder, Binomial LLC | Apache 2.0 |
| Texture container reader | ktx-parse, Don McCurdy | MIT |
| Zstandard decoder | zstddec, Don McCurdy; Zstandard, Meta | MIT; BSD 3-Clause |
| Typefaces | Grenze, The Grenze Project Authors, github.com/Omnibus-Type/Grenze; Pirata One, Rodrigo Fuenzalida and Nicolas Massi (both with fewer characters) | SIL Open Font License 1.1 (ui/fonts/Grenze-OFL.txt, ui/fonts/PirataOne-OFL.txt) |
| Some of the item and skill pictures (ui/art/): concept pictures, cropped and recolored | Made with Meshy, meshy.ai | CC BY 4.0, creativecommons.org/licenses/by/4.0 |
| The pictures of the crafting bench, the materials and the single items (ui/art/bench, m-*, and the g-* named after one item) | Made with ChatGPT (OpenAI) by the game's owner | Made for this game |
| The pictures of the crypt floor, the crypt wall and the mud (bump, roughness and game sizes worked out from them here) | Made with ChatGPT (OpenAI) by the game's owner | Made for this game |
| Portraits on the title and the character list (ui/art/portraits.webp) | Generated with OpenAI for this game | Made for this game |

Made for this game, no outside source: Tobin Marrow's skull, horns, body and animation, the knight's armour and weapon, the monk's clothes, the coffins, spades and candles his dead carry, the Undercroft, the cathedral, its stained glass, tombs, statues and every other prop, all surface textures except the scans above, effects, line icons, music and sounds (generated in code). The other painted pictures of the interface were made for this game and supplied by its owner.

Tools used to make it, not shipped: Blender (GPL), Python, NumPy, FFmpeg, scikit-image, xatlas, ktx2-encoder, meshoptimizer (MIT), esbuild (MIT).

## In the installed apps

- **WebView2Loader.dll** (Windows app only), Copyright (C) Microsoft Corporation, BSD-style licence. The licence text is installed next to it as `WebView2-LICENSE.txt`.
- The Windows installer is made with **NSIS** (zlib/libpng licence).
- The Android app adds no third-party code.
- The app icon is drawn by `app/icon.py`, using letters of IM FELL DW Pica, Igino Marini, iginomarini.com, SIL Open Font License 1.1.
