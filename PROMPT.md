Decisions: Maximum tier; playable game (interactive first-person cutscene), borrowing beat lists and renderAt from the looping-film and Blender templates; an original Cold War scene (fictional state, characters, script, emblem and layout) in place of the Black Ops Cold War "Desperate Measures" scene, with matching pacing, shot grammar and mechanics; Blender (bpy + Cycles) bakes the look and three.js plays it in real time; offline neural TTS voices + Rhubarb lip-sync; "looks the same" is checked against Blender reference renders of its own shot list (SSIM) and the clip's colour grade (histogram), never its content.

```text
Build a first-person, keyboard-played interactive cutscene that runs in the browser: a mole-hunter is called into a colonel's office in a 1981 Eastern Bloc ministry, where tea is poured, a phone call interrupts, and one cup is poisoned. It should feel like a scripted, cinematic scene from a AAA shooter, slow and tense, every prop lit with care. The scene, characters, script and emblems are original. Do not copy any existing game's level, characters, dialogue or HUD.

STEP 0: SKILLS
Before you plan, run the find-skills skill and search for: blender / bpy, 3D character and humanoid rigging, PBR texturing, three.js / WebGL performance, game audio / sound design, text-to-speech, lip-sync, subtitles / captions, visual regression / screenshot diffing. Install and read every relevant skill, and list in NOTES.md which ones you used and for what. Prefer a skill's method over your own default wherever one exists.

BRAND
HERO:    the player, Captain Lukas Arendt, 1.82 m tall. Only his hands and cuffs are seen: olive wool sleeve #4B4A32, white shirt cuff, wedding ring. Eye height 1.68 m standing, 1.22 m seated.
HOST:    Colonel Ilya Varga, 58, 1.78 m. Grey-temple crop, clean-shaven, heavy brow. Khaki tunic #8A7F5C, high-crowned peaked cap with a crimson band #8E1B1E and an original brass emblem (a wheat sheaf around a compass rose, never a real state's insignia). Voice: low, warm, unhurried baritone.
PALETTE: lobby marble #D9D6CC, lobby shadow #6F7470, cool fill #A9C1C8; office mahogany #3A1A12, oxblood leather #5A1712, desk felt #2F4A2A, brass #B08D57, lamp glass green #2E7D4F, tea #3B1F0E, porcelain #F1ECE2; subtitle ink #F2F2F2, speaker name #C8402F, UI surface #000000 at 55%.
WORLD:   (1) Lobby: 9 × 14 m, ceiling 5.2 m, coffered plaster, marble floor with dark inlay bands. Reception desk 3.6 m long, two green banker's lamps, the ministry emblem in relief on the wall behind (1.4 m), a flag on a stand. (2) Corridor of 8 m into (3) Office: 6 × 7 m, ceiling 3.4 m, floor-to-ceiling mahogany bookcases, a framed oil landscape, a leaded window with dusk light #4A5A78. Partners' desk 2.0 × 1.0 m with a green felt inlay. Two oxblood chairs.
PROPS:   brass samovar-style teapot, two porcelain cups and saucers (gold rim, 9 cm wide), a rotary desk telephone, a crystal ashtray with a smouldering cigarette (smoke ribbon), a brass desk lamp with green glass shade, a stamped folder, a fountain pen, and a matchbook with an inked symbol (the clue card).
ACCENTS: tea steam (2 ribbons per cup, 0.25 m tall, rising at 0.06 m/s), cigarette smoke, dust motes in the lamp cone (seeded, 400), a film grain of 0.035, a vignette of 0.28.

SHOT LIST AND BEATS (target length 3:40 on the main path, 30 fps timeline)
B1  0:00–0:20  Lobby, free walk. Receptionist (an original NPC) says the colonel is waiting. Objective toast: "Report to Colonel Varga". Corridor door opens with a creak.
B2  0:20–0:35  Scripted walk into the office. Control locks and the camera eases (1.2 s, cubic-bezier(0.4,0,0.2,1)) into the seated pose. Varga is on the phone with his back half-turned.
B3  0:35–1:05  He hangs up and pours two cups (pour arc 0.9 s, liquid stream as an animated tube mesh). Small talk.
B4  1:05–1:50  Dialogue choice 1 (4 options, 8 s timer, default = silence). Varga's reply branches, then reconverges.
B5  1:50–2:20  The phone rings. Varga turns 70° away for 9 s. Prompt: [E] swap cups / [Q] tip your tea into the plant / do nothing.
B6  2:20–2:55  He slides the matchbook across the felt (0.6 s). The camera pushes in 8° FOV. Dialogue choice 2: accuse / deflect / bluff / drink.
B7  2:55–3:40  Resolution, three endings: (A) he drinks the poisoned cup and collapses forward onto the desk, the cup rolling off; (B) you refuse and he draws a pistol; standoff, fade out; (C) you drink: vision blurs (radial blur 0 → 0.6 over 6 s), fail screen, "Retry from B4".
Then the end card: an "Operation complete" toast plus two original achievement toasts sliding in from the right (0.35 s ease-out, held for 4 s).
Every beat's timeline is driven by window.seek(t) within its beat, so any frame reproduces exactly.

PLAYER AND CONTROLS (keyboard first, mouse optional)
- WASD move 1.4 m/s (walk), Shift 2.2 m/s, acceleration 6 m/s², head bob 0.012 m at 1.8 Hz. Mouse or arrow keys look, 90°/s, pitch clamp ±70°. Seated: look-only, yaw ±55°.
- Dialogue: 1–4 or ↑/↓ + Enter. E and Q are context actions. Space skips one subtitle line. Esc pauses (Resume / Restart scene / Subtitles on/off / Volume / Quality). F toggles fps.
- Touch: on-screen stick bottom-left at 120 px, choice buttons, tap-to-act. Pointer Events, touch-action: none.

CHARACTERS AND ANIMATION
- Build Varga in Blender. Start from an MPFB/MakeHuman CC0 base and use a find-skills-recommended rigging pipeline. About 40k triangles at LOD0. 52 ARKit-style blendshapes or at least 15 visemes, plus brows, blinks (every 2.5–5 s, seeded) and eye saccades. Hands with full finger rigs for the pour, the phone, the cup and the matchbook.
- Body clips are keyframed in Blender (no mocap you don't own): idle breathing (0.22 Hz), phone talk, pour, sip, lean-in, slide matchbook, collapse, draw pistol. 0.25 s crossfades.
- The player's hands get first-person rigs: reach-and-hold cup, swap cups (both hands, 1.1 s), lift to lips.
- Lip-sync: run Rhubarb Lip Sync on each VO line, map its mouth shapes to visemes, and smooth them with a 60 ms window.

AUDIO
- Voice: write about 45 original lines. Generate them with an offline open-weights TTS (Piper or a find-skills pick): a distinct voice each for Varga, Arendt and the receptionist, delivered slow, with pauses written into the text. 48 kHz, normalised to −16 LUFS, Opus files.
- Foley (synthesised or CC0 only, credits in NOTES.md): footsteps on marble vs carpet, door creak, chair leather, porcelain clinks, the pour, the phone ring (2 s on / 4 s off), the receiver click, a lighter, a body fall, a gun cock.
- Ambience: lobby room tone with a long reverb (RT60 1.8 s via a ConvolverNode); the office is drier (0.5 s) with a ticking clock at 1 Hz. Music: a low synthesised string drone that swells under B5–B7, with ducking −8 dB under VO.
- Audio starts on the first key press ("Press any key" title card). Master, VO, SFX and music sliders.

SUBTITLES AND HUD
- Subtitles bottom-centre, 72 px from the bottom, max width 60%, "IBM Plex Sans" 600 at 20 px, line-height 1.35, a 2 px black shadow. Speaker name in PALETTE speaker name, then a colon. Timed from the VO file lengths; a VTT file is generated as well.
- Choice list bottom-left, 24 px numerals, the selected option at 100% opacity and the others at 60%, a thin timer bar draining.
- Toasts top-right, 320 px, PALETTE UI surface, slide in 0.35 s.
- Objective marker: a small diamond above the office door, fading out within 3 m.

LOOK (Maximum)
- Blender 4.2 LTS, Cycles at 1024 samples with OpenImageDenoise. Bake lightmaps (2048² per room, 16-bit) plus an AO map; bake reflection probes for each room. Export glTF 2.0 with meshopt compression and KTX2 (Basis UASTC for normal maps, ETC1S for albedo).
- three.js 0.160.0, WebGL2, PBR MeshPhysicalMaterial (lacquer clearcoat 0.6 on the mahogany, sheen on the felt and wool). Lights: the desk lamp key, 2700 K, as a spot with a 2048 PCF soft shadow; a window fill at 6500 K, 0.3× the key; and the lobby's ceiling fixtures baked in.
- Post: GTAO, bloom (threshold 0.9, lamp shade and brass only), a 0.018 m depth-of-field focus pull to the cup in B6, ACES Filmic tone mapping at exposure 0.9, a warm/teal lift-gamma-gain grade via a 32³ LUT, film grain and a vignette per ACCENTS.
- Fallback per feature to hold 60 fps: drop DOF, then GTAO at half resolution, then the 1024 shadow map, then the LUT for a simple curve. A Quality menu (High / Medium / Low) exposes these.

TECHNICAL
- Deliverable: dist/ containing index.html, the glb/ktx2/opus assets, and serve.mjs (a Node static server on :8080, no dependencies), plus blender/build_scene.py, src/, build.mjs and NOTES.md. No CDN: install three@0.160.0 with npm, and have build.mjs inline node_modules/three/build/three.module.js and every addon used (examples/jsm: GLTFLoader, KTX2Loader, MeshoptDecoder, EffectComposer, GTAOPass, UnrealBloomPass, BokehPass, OutputPass), following their relative imports, rewriting them to three/addons/<path> and putting them in an import map as base64 data: URLs, with the app in an inline module. Copy the Basis transcoder into dist/ (never fetched remotely).
- Fixed 60 Hz simulation with render interpolation. Seeded PRNG (mulberry32, seed 1981). `?beat=B5&t=3.2` jumps to any moment. `?debug=1` shows colliders, fps and draw calls.
- Budgets: ≤ 350 draw calls, ≤ 1.2 M triangles visible, ≤ 1.5 GB of GPU memory, under 180 MB total download. Load time under 6 s on localhost, with a loading bar.
- prefers-reduced-motion: no head bob, no camera push-ins (cuts instead), no blur in the poison ending.
- Resize-safe, pauses on blur, zero console errors or warnings.

AVOID
AVOID: mannequin characters with a stiff jaw-flap. Use visemes from Rhubarb, blinking eyes, and hands that close around props.
AVOID: props floating or intersecting. Every cup, saucer and hand contact is checked against its collider and sits within 2 mm.
AVOID: flat, uniform lighting. The office is lit by the lamp cone with the corners at 8–12% luminance, and the lobby is bright and cool. Keep the two rooms visibly different.
AVOID: robotic TTS read straight through. Split lines at commas, add 0.2–0.6 s pauses, and vary pitch by ±4% per line.
AVOID: subtitles drifting from the audio. Drive them from the audio clock (AudioContext.currentTime), not from setTimeout.
AVOID: dialogue branches that dead-end. Every choice reaches B6 or an ending; test them all.
AVOID: smoke and steam as alpha billboards that pop. Use curl-noise ribbons, depth-faded, 16 segments.
AVOID: copying any real game's script, characters, insignia or HUD layout. Every line, name and emblem is original.

DEFINITION OF DONE
Reference board: render each of these 12 shots in Blender Cycles at 1280×720 as ref/shotNN.png: lobby wide, reception close, door, seated reveal, pour, cup close-up, phone turn, matchbook slide, push-in, ending A, ending B, end card. These are the look target.
Run 3 review-and-fix rounds. In each round:
1. Start serve.mjs, open it in headless Chromium, Firefox and WebKit (Playwright), and capture the same 12 shots in real time via ?beat & t at 1280×720.
2. Compute SSIM against ref/: each shot ≥ 0.82 by the final round. Also compute the mean luminance and a 32-bin hue histogram against frames sampled every 6 s from the user's reference clip (mood only): mean luminance within ±12%, histogram chi-square under 0.25. Write a table to NOTES.md.
3. Polish checklist, each confirmed in a screenshot: the brass shows a lamp highlight; the felt shows sheen at grazing angles; steam is visible against the bookcase; the cigarette ember blooms; Varga's eyes catch a catchlight; the cup rim is gold and not aliased (MSAA 4× or SMAA); the subtitle is readable over the brightest lobby frame (contrast ≥ 7:1); no texture is blurrier than 512 px per metre at 0.6 m.
4. Script full keyboard playthroughs of all three endings and every option of both choices. Confirm VO, subtitle, lip-sync onset within 80 ms, and every toast.
5. Performance: fps ≥ 58 at High on a 1440×900 window, and ≥ 50 under a 4× CPU throttle at Medium. Log the draw calls and triangles.
6. Offline: with the network blocked, there are zero external requests and THREE.REVISION 160 is logged once.
7. The console is clean in all three browsers; touch controls work at 390×844.
Fix every failure and repeat. Deliver the 12 shot pairs side by side, the NOTES.md table, a 30-second capture of each ending (ffmpeg), and a one-line result per check.
```

## Follow-up revisions

```text
If Varga's face looks waxy or dead in the close-ups: add skin SSS (subsurfaceColor #B5543F, thickness 0.35 cm via MeshPhysicalMaterial transmission 0.08), a 2K pore normal map at 0.4 strength, and micro head sway of 0.6° at 0.15 Hz during every line.
```

```text
If the office reads too dark or muddy next to ref/ (SSIM < 0.82 on shots 4–9): raise the desk lamp key by 30%, set the bookcase fill floor at 10% luminance, and re-bake the office lightmap at 4096² with 2048 Cycles samples.
```

```text
If the dialogue feels rushed or flat: add 0.4 s of silence before each Varga answer, hold every choice timer at 10 s, and re-generate the VO with Piper length_scale 1.15 and noise_scale 0.7.
```

Best run in: Opus 5.5 at high effort in a long Claude Code session with Blender 4.2, Node and Playwright installed, because the Blender baking, VO generation and three verification rounds take hours of agent time.
