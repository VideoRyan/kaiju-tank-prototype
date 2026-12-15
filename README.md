# 怪獣戦車 KAIJU TANK — Neo-Shōwa 2049 (prototype)

A third-person tank vs. kaiju browser game set in a procedurally generated Japanese small town with near-future touches.
It is a single self-contained `index.html` built on Three.js r160. There are no other assets: all textures, signs and sounds are generated in code.

Location: `/home/box/games/kaiju-tank-prototype/` (a copy is also kept at `/workspace/games/kaiju-tank/`).

## How to run

**Option A (recommended, works offline):** serve the folder locally so the bundled `vendor/three.module.js` is used:

```bash
cd /home/box/games/kaiju-tank-prototype && python3 -m http.server 8000
# then open http://localhost:8000 in Chrome / Firefox / Edge
```

**Option B:** double-click / open `index.html` directly (file://). Browsers block local module imports over file://,
so the game automatically falls back to loading Three.js from the unpkg CDN (needs internet).

Click **DEPLOY**, then click in the game to lock the mouse. Press P or Esc to pause.

## Controls

| Input | Action |
|---|---|
| W / S or ↑ / ↓ | Drive forward / reverse |
| A / D or ← / → | Rotate hull (tank steering) |
| Mouse | Aim turret + orbit camera (pointer lock) |
| Left click / Space | Main cannon (splash damage) |
| Right click (hold) / E | Coaxial machine gun |
| Shift | Boost (also lets you ram buildings, props and small kaiju) |
| P / Esc | Pause |

## Gameplay

- **Waves** of kaiju with rising difficulty. A boss wave arrives every 4th wave.
  - **GOJIRAPTOR** (big lizard): tail-spin swipe that knocks you back, plus a charged atomic breath beam that sweeps toward you. Strafe out of it!
  - **KANI-DAIŌ** (giant crab): leaps and slams down with a shockwave, and charges at you sideways.
  - **MOSU-NEON** (flying moth): circles overhead and lobs glowing spore bombs.
  - **SPAWNLINGS**: fast little critters that eat civilians and nibble your tank. Run them over for a SPLAT bonus.
  - **KING OMEGA-ZILLA** (boss): a huge red lizard with a red beam and a boss health bar.
- **Destruction:** every building has HP. Tank shells, ramming, kaiju stomps, tail swipes, beams and shockwaves damage buildings. They smoke and burn, then collapse with debris, a dust cloud and rubble. Utility poles (with their wires), vending machines, parked cars (they explode and chain-react), trees and delivery drones can all be destroyed.
- **Civilians** wander the sidewalks and panic when kaiju or explosions are near. They run for the four green **避難所 SHELTER** beacons. Saved = +50. They can be squashed by kaiju, debris, explosions, your machine gun or your treads (gore splats). Killing one yourself costs −100.
- **Scoring:** kaiju kills (50 to 5000), +25 per building you wreck, +5 per prop, a wave-clear bonus, and civilian saves and penalties.
- **Survival:** 200 armor that slowly regenerates after 4 s without damage. Green repair crates drop from dead kaiju and sometimes from rubble (+45), and you get a +40 repair after each wave. Forgiving, but you can still die.
- **Juice:** screen shake, muzzle flash and recoil, hit markers, floating score popups, explosion and smoke particles, slow-motion on big kills, a red damage vignette, and synthesized WebAudio SFX (cannon, MG, explosions, stomps, roars, beam hum, sirens, screams).
- **HUD:** armor bar, score, wave, kaiju remaining, civilians saved/lost, city integrity %, reload bar, per-kaiju health bars, boss bar, and a minimap.
- **Town:** narrow street grid, 2–8 story buildings with tiled hip roofs, shop awnings, vertical kanban signs and horizontal shop signs in Japanese, a konbini with striped fascia, vending machines, utility poles with sagging wires, a shrine with a red torii and sakura trees, a park with a fountain and a holographic sculpture, crosswalks and 止まれ road markings, neon strips, rotating holographic billboards, delivery drones, an elevated maglev line with a moving train, and Mt. Fuji at dusk.

## Files

- `index.html`: the whole game (HTML + CSS + JS module)
- `vendor/three.module.js`: Three.js r160, bundled for offline use
- `screenshots-test/`: screenshots from the automated headless test run

## Known limitations (prototype)

- Physics is "physics-lite": debris bounces but is not simulated against buildings, and buildings collapse as whole units with a sink animation and flying chunks (they are not split voxel by voxel).
- Civilian pathing is simple steering plus wall sliding, so the odd civilian can get stuck on a corner.
- Kaiju walk straight through buildings (by design, they crush them). Spawnlings slide around buildings.
- About 1000 draw calls at peak. A dedicated GPU or a recent integrated GPU should run it smoothly. For more speed, lower `setPixelRatio` or turn off `renderer.shadowMap.enabled` near the top of the script.
- No save, settings menu or gamepad support yet.
