# 怪獣戦車 KAIJU TANK — Neo-Shōwa 2049 (prototype) — v0.5.1 (Pause-menu full screen)

A third-person tank vs. kaiju browser game set in a procedurally generated Japanese small town with near-future touches.
It is one codebase, a single `index.html` built on Three.js r160, that plays on **desktop (keyboard + mouse), controllers (Gamepad API) and phones/tablets (touch)**. There are no image or sound assets: all textures, signs and sounds are generated in code. The only extra files are small PWA helpers (manifest, service worker, SVG icons).

Location: `/home/box/games/kaiju-tank-prototype/` (a copy is also kept at `/workspace/games/kaiju-tank/`).

## How to run

**Option A (recommended, works offline):** serve the folder locally so the bundled `vendor/three.module.js` is used:

```bash
cd /home/box/games/kaiju-tank-prototype && python3 -m http.server 8000
# then open http://localhost:8000 in Chrome / Firefox / Edge
```

**Option B:** double-click / open `index.html` directly (file://). Browsers block local module imports over file://,
so the game automatically falls back to loading Three.js from the unpkg CDN (needs internet).

**Option C (phone / tablet):** see [Playing on a phone](#playing-on-a-phone) below.

Click **DEPLOY** (or press **A / ✕ / Start** on a controller, or tap it on a touch screen). With keyboard and mouse, click in the game to lock the mouse; on a controller no pointer lock is needed. Press P / Esc / Start to pause.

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
| Drive into the ▲ SAM ring | Anti-air missile vs flying kaiju (all input methods) |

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

### Touch (phones and tablets, landscape)

The touch layer only appears on touch devices (`pointer: coarse` / touch points). All three input methods feed one shared control state, so you can switch between them at any time; hints and the title-screen table follow your last input.

| Touch | Action |
|---|---|
| Left ~40% of the screen: put a thumb down anywhere | Floating virtual joystick appears under your thumb. Up / down = drive forward / reverse (analog), left / right = rotate hull |
| Right side: drag | Aim turret + camera (gentle aim assist pulls toward a kaiju near the crosshair, weaker while you swipe fast) |
| Right side: quick tap | Fire main cannon |
| **FIRE** (big magenta button) | Hold to fire the cannon; you can also drag on it to aim while firing |
| **MG** (yellow) | Hold for the machine gun; also drag-to-aim |
| **BOOST** (cyan) | Toggle boost on/off (switches itself off after 1.5 s of not driving) |
| ⟲ | Recenter camera behind the tank |
| ❚❚ (top) | Pause (pause menu has the graphics toggle) |
| ⛶ (top) | Toggle fullscreen |

Multi-touch is supported: drive with the left thumb while aiming and holding FIRE / MG with the right. Hits vibrate the phone (`navigator.vibrate`, Android only). Page scrolling, pinch-zoom, double-tap zoom and long-press menus are blocked during play.

## Playing on a phone

1. The game must be reachable from the phone:
   - **GitHub Pages** (Settings → Pages → deploy from `main`, root) gives an `https://` URL. Pages on a private repo needs a paid plan, otherwise make the repo public. HTTPS is the best option: fullscreen, landscape lock, the service worker / "Add to Home Screen" and Bluetooth controllers all work.
   - **Same Wi-Fi:** run `python3 -m http.server 8000 --bind 0.0.0.0` on your computer and open `http://<computer-LAN-IP>:8000` on the phone. Touch controls work, but plain-http LAN pages are not a secure context, so controllers, the service worker and (on some browsers) fullscreen are unavailable.
2. Hold the phone **sideways**. In portrait a "Rotate to landscape" screen appears and the game pauses.
3. Tap **DEPLOY**: the game tries to go fullscreen and lock landscape (Android Chrome). The first tap also unlocks audio. Use the **⛶ Fullscreen** button on the title screen or the ⛶ HUD button any time.
   If a notification or app switch kicks you out of full screen, open **Pause** (II) and tap **⛶ FULL SCREEN** to go back in (v0.5.1).
4. Optional: Chrome menu → *Add to Home screen* / *Install app* (or Safari Share → *Add to Home Screen*) to launch it fullscreen like an app.
5. **Bluetooth controllers on phones:** pair an Xbox / PlayStation pad with the phone, open the game over https (or localhost), press a button: the controller works exactly as on desktop and touch buttons hide their hints in favour of controller hints.

### Graphics quality

- Phones and tablets start on **LOW** automatically; desktops on **HIGH**.
- Switch from the title screen ("Graphics: … (tap to switch)") or the pause menu. The choice is remembered (localStorage); switching restarts the game.
- Force a preset with the URL: `index.html?quality=low` or `index.html?quality=high`.
- LOW = render scale 1.25×, 1024 shadow map updated every other frame with cheaper filtering, tighter shadow range, closer fog, distance-culled buildings, fewer civilians / cars / drones, smaller particle and decal pools, less debris. Gameplay is identical.

## Gameplay

- **Waves** of kaiju with rising difficulty. A boss wave arrives every 4th wave.
  - **BAKURYŪ** (big lizard): tail-spin swipe that knocks you back, plus a charged atomic breath beam that sweeps toward you. Strafe out of it!
  - **KANI-DAIŌ** (giant crab): leaps and slams down with a shockwave, and charges at you sideways.
  - **NEON-YAGA** (flying moth): circles overhead at 16–22 m. Before each spore-bomb run it screeches and **swoops down to ~9 m**; that's your window for cannon and MG. The MG has a light flak assist that snaps onto a flyer within ~6° of the crosshair.
- **🚀 SAM SITE (anti-air):** whenever a flying kaiju is alive, a SAM launcher truck rises out of a hatch on a nearby street. It has a cyan light beam, a ▲ icon on the minimap and an on-screen ▲ SAM marker with distance (it points to the edge of the screen when the site is off-screen). **Drive the tank into its ground ring** and hold position for ~1.2 s (lock-on ring + beeps). It fires a homing missile with a smoke trail that **instantly kills the nearest flyer** (+500 SAM bonus on top of the kill score, big explosion, slow-mo, “SPLASH ONE!”). Then it reloads for 9 s (orange ring/marker) and fires again at the next flyer if you stay in the ring. Kaiju trample it and moths sometimes bomb it; if it's destroyed, a new site deploys elsewhere ~6 s later. Once the skies are clear it stands down. No button needed, so it works the same on keyboard, controller and touch.
  - **SPAWNLINGS**: fast little critters that eat civilians and nibble your tank. Run them over for a SPLAT bonus.
  - **RYŪŌ OMEGA** (boss): a huge red lizard with a red beam and a boss health bar.
- **Destruction:** every building has HP. Tank shells, ramming, kaiju stomps, tail swipes, beams and shockwaves damage buildings. They smoke and burn, then collapse with debris, a dust cloud and rubble. Utility poles (with their wires), vending machines, parked cars (they explode and chain-react), trees and delivery drones can all be destroyed.
- **Civilians** wander the sidewalks and panic when kaiju or explosions are near. They run for the four green **避難所 SHELTER** beacons. Saved = +50. They can be squashed by kaiju, debris, explosions, your machine gun or your treads (gore splats). Killing one yourself costs −100.
- **Scoring:** kaiju kills (50 to 5000), +25 per building you wreck, +5 per prop, a wave-clear bonus, and civilian saves and penalties.
- **Survival:** 200 armor that slowly regenerates after 4 s without damage. Green repair crates drop from dead kaiju and sometimes from rubble (+45), and you get a +40 repair after each wave. Forgiving, but you can still die.
- **Juice:** screen shake, muzzle flash and recoil, hit markers, floating score popups, explosion and smoke particles, slow-motion on big kills, a red damage vignette, and synthesized WebAudio SFX (cannon, MG, explosions, stomps, roars, beam hum, sirens, screams).
- **HUD:** armor bar, score, wave, kaiju remaining, civilians saved/lost, city integrity %, reload bar, per-kaiju health bars, boss bar, and a minimap.
- **Town:** narrow street grid, 2–8 story buildings with tiled hip roofs, shop awnings, vertical kanban signs and horizontal shop signs in Japanese, a konbini with striped fascia, vending machines, utility poles with sagging wires, a shrine with a red torii and sakura trees, a park with a fountain and a holographic sculpture, crosswalks and 止まれ road markings, neon strips, rotating holographic billboards, delivery drones, an elevated maglev line with a moving train, and Mt. Fuji at dusk.

## Files

- `index.html`: the whole game (HTML + CSS + JS module), including the input layer for keyboard/mouse, gamepad and touch
- `manifest.webmanifest`: PWA manifest (fullscreen, landscape)
- `sw.js`: service worker (network-first with offline fallback; only registers over http(s), skipped on file:// or with `?nosw`)
- `icons/icon.svg`, `icons/icon-maskable.svg`: app icons (SVG)
- `vendor/three.module.js`: Three.js r160, bundled for offline use
- `screenshots-test/`: screenshots from the automated headless test runs (`08-gamepad.png` is from the mocked-controller test)

## Known limitations (prototype)

- Physics is "physics-lite": debris bounces but is not simulated against buildings, and buildings collapse as whole units with a sink animation and flying chunks (they are not split voxel by voxel).
- Civilian pathing is simple steering plus wall sliding, so the odd civilian can get stuck on a corner.
- Kaiju walk straight through buildings (by design, they crush them). Spawnlings slide around buildings.
- About 1000 draw calls at peak. A dedicated GPU or a recent integrated GPU should run it smoothly. For more speed, lower `setPixelRatio` or turn off `renderer.shadowMap.enabled` near the top of the script.
- Touch: no button remapping or sensitivity slider yet. Boost is a toggle (two thumbs are already busy). iPhones/iPads have no Fullscreen API for pages and can't lock orientation, so on iOS use *Add to Home Screen* for a full-screen launch and hold the phone sideways. `navigator.vibrate` does not exist on iOS.
- Icons are SVG only. Android/Chrome uses them fine; iOS ignores SVG apple-touch-icons, so the home-screen icon on iOS is a page snapshot.
- Phone performance depends on the GPU: LOW should be playable on mid-range 2021+ phones, but busy boss fights with many collapsing buildings can still dip. Use `?quality=low` if a tablet picks HIGH.
- No save or settings menu yet. Controller button remapping, sensitivity options and aim-assist strength aren't configurable yet. Rumble depends on browser support (Chrome/Edge support it; Firefox and Safari mostly don't).
- The Gamepad API generally needs a secure context. http://localhost and file:// are fine; a plain-http LAN IP may not expose controllers.

## Changelog

### v0.5.1 (2026-12-20) — Pause-menu full screen (issue #1)
- **Full Screen toggle in the pause menu** on phones and tablets (touch devices). If a notification, call or app switch kicks the game out of full screen, open Pause and tap **⛶ FULL SCREEN** to go back in (landscape lock is requested again where supported). While in full screen the button reads **✕ EXIT FULL SCREEN**.
- The label stays in sync whenever Pause opens and on every `fullscreenchange` / `webkitfullscreenchange`. Tapping it keeps the game paused and doesn't touch the joystick or aim state.
- Browsers without the Fullscreen API (iPhone Safari) show a disabled **FULL SCREEN: N/A** button with a tip to use *Share → Add to Home Screen*. It never throws.
- Hidden on desktop (mouse/keyboard); the title-screen Fullscreen button is unchanged.
- Service-worker cache bumped to `kaiju-tank-v0.5.1`.

### v0.5 (2026-12-20) — Cinematic monster intros
- **Every wave opens with a 3.4–4.0 s tokusatsu-style intro** for the arriving kaiju: letterbox bars, a title card (wave number, original name + Japanese name, epithet, threat class, height/mass, signature attack), a procedural WebAudio roar, stinger and air-raid siren, and per-monster camera choreography:
  - **KANI-DAIŌ 蟹大王** (crab, *Armored Tyrant of the Tidal Flats*, class B): low orbit while it rears up and snaps its claws, then a snap-zoom.
  - **BAKURYŪ 爆竜** (lizard, *The Blast Dragon from the Deep Trench*, class A): ground-level push-in that tilts up to the roaring head; footstep shakes and a glowing spine.
  - **NEON-YAGA 夜蛾ネオン** (moth, *Phosphor Moth of the Midnight Sky*, class B+ · AERIAL): low street camera tracking its swoop across the skyline with wing flaps and phosphor sparkles.
  - **RYŪŌ OMEGA 竜王オメガ** (boss, *The Crimson Dragon King Awakens*, class S — CATASTROPHIC): high crane shot that descends to street level for the roar.
  - Waves with several big kaiju get a wide crane shot and a “+N more incoming” line.
- The featured kaiju enters at the end of a street, and the camera lifts automatically, so buildings don't block its face.
- **Skip:** Space / Enter / Esc / click, gamepad A / B / Start, or tap. The prompt matches your input device. There is a 0.35 s grace period, and held keys or buttons don't skip by accident.
- **Safety:** during the intro your tank can't take damage. Enemy attacks, projectiles and movement freeze, and wave, SAM and boost timers pause. HUD and touch controls are hidden. Afterwards the camera eases back behind the tank over 0.7 s, inputs are cleared (no stuck keys, sticks or pointer lock), and the camera is already facing the new monster.
- **Mute:** press **M** or use the pause-menu **Sound** button (saved between sessions). Intro audio follows mute and the browser's audio-unlock rules.
- Kaiju renamed to original names: BAKURYŪ (lizard), NEON-YAGA (moth), RYŪŌ OMEGA (boss).
- Service-worker cache bumped to `kaiju-tank-v0.5`.

### v0.4 (2026-12-15) — SAM site
- **Bug fix (unreachable moth):** the aim pitch was clamped to +0.32 rad (~18°) and the camera sat near street level behind the tank, so the aim ray topped out at ~15 m height at 45 m range, while NEON-YAGA hovered at 18–26 m on a 32 m orbit around you with a single small body hitbox. It was effectively impossible to hit (0% of frames reachable in the automated test).
  - Max aim pitch raised to +0.8 rad (~46°); when you aim up, the camera rises above the turret instead of sinking into the street. Barrel elevation follows.
  - The moth now cruises a bit lower (16–22 m, 30 m orbit) and swoops to ~9 m for every spore-bomb run (with a screech as a warning).
  - Moth wings now have hitboxes; the MG gets a light flak assist against flyers.
- **New: SAM site** (suggested by a player). It spawns on a street when a flyer is alive. Drive into its ring to auto-launch a homing missile that one-shots the nearest flyer. It reloads, can be damaged by kaiju, respawns if destroyed and stands down when the skies are clear. It shows on the minimap and with an on-screen marker, banner and toasts. It works for boss waves with several moths.
- Title-screen controls table has an “Anti-air (flyers)” row; version label v0.4.


### v0.3 (2026-12-14) — mobile
- One codebase for desktop, controller and touch: a new input abstraction layer merges keyboard/mouse, gamepad and touch into one control state (move, turn, boost, cannon, MG, look).
- Touch controls (only on touch devices): floating left joystick, drag-to-aim on the right with gentle aim assist, tap-to-fire, big FIRE / MG / BOOST buttons, recenter, pause and fullscreen buttons. Full multi-touch, safe-area (notch) aware layout; scrolling, zoom and long-press menus are blocked.
- Adaptive hints and title-screen controls table for keyboard / controller / touch.
- Landscape: "Rotate to landscape" overlay (auto-pauses in portrait), fullscreen + `screen.orientation.lock('landscape')` on DEPLOY, fullscreen buttons on the title screen and HUD.
- Graphics presets: automatic LOW on mobile, manual toggle (title + pause menu, remembered), `?quality=low|high` URL parameter.
- Audio unlocks on the first tap and suspends/resumes when the tab is hidden/shown (game auto-pauses when hidden).
- PWA: mobile meta tags, web manifest, SVG icons, service worker (http(s) only). Bluetooth controllers work on mobile Chrome over https.
- HUD FPS counter now measures real frame time (was capped by the 50 ms simulation step).


### v0.2 (2026-12-14)
- Controller support through the browser Gamepad API (standard mapping): analog drive and turn, right-stick aim with deadzone and response curve, RT cannon, LT/RB machine gun, LB/A boost, Y recenter, Start pause.
- Light gamepad aim assist that pulls gently toward the kaiju nearest the crosshair.
- Rumble feedback on cannon fire, damage, nearby stomps, kills and tank death, where supported.
- Hot-plug: connect/disconnect toasts, and on-screen hints that switch between keyboard and controller layouts based on your last input. No pointer lock when playing on a controller.
- A / Start activates DEPLOY, REDEPLOY and resume.
- The title screen controls table lists keyboard and controller side by side, and a small version label (v0.2) was added.

### v0.1 (2026-12-14)
- First playable prototype: procedural Japanese town, destructible buildings and props, fleeing civilians, four kaiju types plus a boss, waves, HUD, minimap, particles, screen shake and WebAudio SFX.
