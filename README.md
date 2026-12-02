# Hollow Wood

A browser-based 3D horror-fantasy forest crawl. Build a hero, walk into a haunted wood, and let the dice decide what happens.

## Features

- **Hero creation:** name, race (Human, Elf, Dwarf, Halfling), class (Fighter, Rogue, Cleric, Wizard), 27-point buy for six abilities. Look options: body, build, weapon, shield (+1 AC), quiver and armour. Each class sets sensible defaults.
- **Free movement:** third-person camera that follows smoothly and pulls in when a tree stands between you and the lens. WASD or arrow keys, Shift to run, drag to look, scroll to zoom. Trees block your path.
- **Decisions and rolls:** walk up to a glowing beacon to meet an event. Each choice is a d20 check against a DC, shown on a rolling die in the middle of the screen.
- **Hidden traps:** the first step near a trap triggers a Perception check. Failing it means a saving throw against the trap. Press E to disarm revealed spike traps.
- **Creatures:** Hollow Stalkers, Bog Wraiths and Shadow Wolves wander the wood. A Stealth check decides whether they notice you. Space strikes, with attack and damage rolls.
- **XP tracks:** every reward adds to one of five tracks (combat, scout, survival, lore, trick). Each track ranks from 1 to 6, and each rank-up lets you pick one of three upgrades from that track's pool.
- **Level ups:** total XP sets your level (up to 10). Each level adds hit points, proficiency grows, and you raise one ability by 1.
- **Win condition:** reach the Hollow King's heart far out in the wood and lay him to rest.

## Art

Characters, animations, trees, rocks, props and gear come from the KayKit packs by Kay Lousberg, released under CC0 (public domain dedication):

- KayKit Adventurers 2.0 (character bodies, Rig_Medium animation clips, weapons and shields)
- KayKit Forest Nature Pack 1.0 (trees, bushes, rocks and grass, drawn with instancing)
- KayKit Dungeon Pack 1.1 (chests, stumps, the spike trap tile and the grave pillar)

The files live in `assets/kaykit/`, and each pack's licence is in `assets/kaykit/licenses/`. Attribution is not required, but it is appreciated: kaylousberg.com.

Quaternius (CC0, public domain dedication) supplies the Universal Animation Library and the Fantasy Props MegaKit:

- Universal Animation Library: the sword attack and spell cast clips, retargeted onto the hero's Rig_Medium skeleton at load time (`assets/ual/`)
- Fantasy Props MegaKit: candles, cauldron, potion, barrel and crate around the camps and graves (`assets/props/`)

Their licences are in `assets/licenses/`. Quaternius: quaternius.com.

The creatures, the Hollow King's heart and the beacons are still simple procedural shapes, because none of the packs include monsters.

## Run locally

The art loads over HTTP, so open the folder through a static server rather than the file system:

    python3 -m http.server 8000

Then visit http://localhost:8000. Three.js and the glTF loader load from a CDN, so you need an internet connection.

## Host on GitHub Pages

1. Create a repository and add `index.html`, `README.md` and the `assets/` folder at the root.
2. Go to **Settings → Pages**, set the source to the `main` branch, root folder.
3. Your game will be live at `https://<user>.github.io/<repo>/`.

## Next steps

- Save the hero and progress to `localStorage` so a reload does not reset the run.
- Add per-class abilities at each level.
- Replace the procedural creatures with rigged monsters.
