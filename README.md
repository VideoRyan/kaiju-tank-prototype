# 怪獣戦車 KAIJU TANK — Neo-Shōwa 2049 (prototype) — v0.2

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

Click **DEPLOY** (or press **A / ✕ / Start** on a controller). With keyboard and mouse, click in the game to lock the mouse; on a controller no pointer lock is needed. Press P / Esc / Start to pause.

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

### Controller (Gamepad API, standard mapping: Xbox / PlayStation / generic)

Plug in or pair a controller and press any button; a "🎮 Controller connected" toast appears. On-screen hints follow whichever input you used last.

| Input | Action |
|---|---|
| Left stick ↑ / ↓ | Drive forward / reverse (analog) |
| Left stick ← / → | Rotate hull |
| Right stick | Aim turret + camera (0.15 radial deadzone, response curve, light aim assist toward kaiju near the crosshair) |
| RT / R2 (button 7) | Main cannon |
| LT / L2 (button 6) or RB / R1 (button 5) | Machine gun |
| LB / L1 (button 4) or A / ✕ (button 0) | Boost |
| Y / △ (button 3) | Recenter camera behind the tank |
| Start / Options (button 9) | Pause / resume |
| A / ✕ or Start | DEPLOY on the title screen, REDEPLOY on game over, resume when paused |

Rumble (dual-rumble) fires on the cannon, when you take damage, on nearby kaiju stomps, on kaiju kills and when the tank is destroyed, if the browser and controller support it. Keyboard and mouse keep working at the same time.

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
- `screenshots-test/`: screenshots from the automated headless test runs (`08-gamepad.png` is from the mocked-controller test)

## Known limitations (prototype)

- Physics is "physics-lite": debris bounces but is not simulated against buildings, and buildings collapse as whole units with a sink animation and flying chunks (they are not split voxel by voxel).
- Civilian pathing is simple steering plus wall sliding, so the odd civilian can get stuck on a corner.
- Kaiju walk straight through buildings (by design, they crush them). Spawnlings slide around buildings.
- About 1000 draw calls at peak. A dedicated GPU or a recent integrated GPU should run it smoothly. For more speed, lower `setPixelRatio` or turn off `renderer.shadowMap.enabled` near the top of the script.
- No save or settings menu yet. Controller button remapping, sensitivity options and aim-assist strength aren't configurable yet. Rumble depends on browser support (Chrome/Edge support it; Firefox and Safari mostly don't).
- The Gamepad API generally needs a secure context. http://localhost and file:// are fine; a plain-http LAN IP may not expose controllers.

## Changelog

### v0.2 (2026-12-14)
- Controller support through the browser Gamepad API (standard mapping): analog drive and turn, right-stick aim with deadzone and response curve, RT cannon, LT/RB machine gun, LB/A boost, Y recenter, Start pause.
- Light gamepad aim assist that pulls gently toward the kaiju nearest the crosshair.
- Rumble feedback on cannon fire, damage, nearby stomps, kills and tank death, where supported.
- Hot-plug: connect/disconnect toasts, and on-screen hints that switch between keyboard and controller layouts based on your last input. No pointer lock when playing on a controller.
- A / Start activates DEPLOY, REDEPLOY and resume.
- The title screen controls table lists keyboard and controller side by side, and a small version label (v0.2) was added.

### v0.1 (2026-12-14)
- First playable prototype: procedural Japanese town, destructible buildings and props, fleeing civilians, four kaiju types plus a boss, waves, HUD, minimap, particles, screen shake and WebAudio SFX.
