Decisions: Maximum tier, photoreal revision; a playable first-person interactive cutscene; engine moved from three.js to Unreal Engine 5.5 (Lumen hardware ray tracing, Nanite, MegaLights, Substrate, MetaHuman, Chaos physics), because real-time photorealism isn't achievable in a browser; Blender kept for custom props and baking detail; an original Cold War scene (fictional state, characters, script and emblem) in place of the Black Ops Cold War "Desperate Measures" scene, with matching pacing and mechanics; "photoreal" is checked against UE's own Path Tracer renders and real photo references, plus a per-shot CG-tell audit.

```text
Build a photoreal, first-person, keyboard-played interactive cutscene in Unreal Engine 5.5: a mole-hunter is called into a colonel's office in a 1981 Eastern Bloc ministry, where tea is poured, a phone call interrupts, and one cup is poisoned. The target is that a still frame could pass for a film photograph: real materials, real light, real physical behaviour. It must hold up better than a 2020 AAA cutscene viewed side by side. Every character, line, emblem and layout is original; copy no existing game.

STEP 0: SKILLS AND SETUP
- Run the find-skills skill first. Search for: unreal engine / UE5 Python / editor automation / UE MCP, metahuman, blender / bpy, photogrammetry and PBR texturing, lighting / cinematography, Niagara VFX, Chaos physics, game audio, expressive text-to-speech, lip-sync / audio-to-face, subtitles, image-quality metrics / screenshot diffing. Install and read every relevant one, and log in NOTES.md which you used and for what. Prefer a skill's method over your own default.
- Requirements: Windows 10/11, an RTX 3080-class GPU or better (hardware ray tracing), UE 5.5+, Blender 4.2 LTS, Python 3.11, ffmpeg. If any is missing, stop and list exactly what to install.
- Drive the editor with UE's Python API (unreal module) and Remote Control, or a UE MCP server found in step 0, so every build step is a script in tools/ and can be re-run.

BRAND
HERO:    the player, Captain Lukas Arendt, 1.82 m tall. Only his hands and cuffs are seen: olive wool sleeve, white cotton shirt cuff with a slight fray, a worn gold wedding ring, nicotine-stained right index finger.
HOST:    Colonel Ilya Varga, 58, 1.78 m. A MetaHuman built from scratch in MetaHuman Creator, not a preset: grey temples, a weathered face, crow's feet, a faint scar on the left eyebrow, heavy-lidded eyes. Khaki wool tunic with an original brass emblem (a wheat sheaf around a compass rose, never a real state's insignia) and a crimson-banded peaked cap.
PALETTE: grade targets, not flat colours. Lobby: marble #D9D6CC, cool daylight 6500 K. Office: mahogany #3A1A12, oxblood leather #5A1712, desk felt #2F4A2A, brass #B08D57, tea #3B1F0E, porcelain #F1ECE2, lamp 2700 K, dusk window #4A5A78. UI: subtitle ink #F2F2F2, speaker name #C8402F, panel #000000 at 55%.
WORLD:   (1) Lobby: 9 × 14 m, ceiling 5.2 m, coffered plaster, polished marble with dark inlay bands. Reception desk 3.6 m, two banker's lamps with green glass shades, the emblem in relief (1.4 m), a flag on a stand. (2) Corridor 8 m long, runner carpet. (3) Office: 6 × 7 m, ceiling 3.4 m, mahogany bookcases floor to ceiling, an oil landscape, a leaded window at dusk with light rain, a partners' desk 2.0 × 1.0 m with a green felt inlay, two oxblood chesterfield chairs.
PROPS:   brass teapot, two gold-rimmed porcelain cups and saucers (9 cm), a bakelite rotary phone with a coiled cord, a crystal ashtray with a lit cigarette, a fountain pen, a stamped folder with paper-clipped photos, and a matchbook with an inked symbol (the clue).

PHOTOREAL STANDARD (applies to everything)
- Materials: Substrate materials, scanned or measured. Use Fab assets (free or user-owned, licensed for this use), Poly Haven (CC0) or ambientCG (CC0) at 4K–8K, with credits logged. Albedo values stay in physically plausible ranges (no pure black or white; check with the Lumen albedo view, 0.04–0.9). Every hero surface carries wear: fingerprints and smudges on the brass and phone (roughness 0.25–0.55 via a breakup map), a felt nap direction with sheen, wood with clearcoat over the grain plus dust in the recesses, chipped porcelain glaze near a handle, worn leather on the chair arms, a cracked marble vein, scuffed floor near the door.
- Geometry: Nanite for the static set, with real bevels on every edge (no 90° knife edges, minimum 1 mm bevel). The books are modelled with varied spine heights, lean angles, and pages visible at the tops.
- Lighting: Lumen with hardware ray tracing at the Epic GI and reflection setting, MegaLights for many local lights. Physically based units: lamp bulb 60 W ≈ 800 lm, 2700 K, IES profile; the lobby ceiling fixtures use real IES files; the window is a rectangular light plus a sky and dusk sun at 6500 K. A Local Exposure and exposure range locked per room (lobby EV 9, office EV 5.5), never auto-pumping mid-shot. Volumetric fog at 0.01 density, so lamp cones and window rays read gently. Contact shadows on, and ray-traced shadows with an area-light source radius on the lamp (0.05 m).
- Camera: a Cine Camera rig for the player's view. 24 mm equivalent standing, 28 mm seated. f/2.8 depth of field in close-ups with real focus pulls. Subtle handheld noise (0.15° at 0.4 Hz). Film-like motion blur 0.5 (180° shutter). No chromatic aberration above 0.1. Gentle lens distortion and vignette. Grain 0.25 at 35 mm stock scale. Grade in a 33³ LUT authored in DaVinci Resolve or an equivalent, toward a warm Kodak Vision3 500T look in the office and cooler, cleaner tones in the lobby.
- Characters: MetaHuman at Cinematic LOD in close-ups. Strand-based groom for the hair, eyebrows, lashes and stubble. Skin uses dual-lobe specular, subsurface profile and micro-detail; check it under the lamp key. Chaos Cloth on the tunic skirt and sleeves. Eyes with caustic, wet meniscus and a catchlight from the lamp in every close-up.
- Performance: facial animation from MetaHuman Animator's audio-driven mode on every VO line, layered with hand-keyed brow and eye darts. Body from keyframed animation retargeted with IK Retargeter, with Control Rig for hand contact: fingers wrap cup handles and the phone receiver with zero visible penetration. Breathing (0.22 Hz), weight shifts, micro-blinks every 2.5–5 s. Never hold a frozen pose for more than 1.5 s.
- Physics:
  - Chaos rigid bodies for the cups, saucers, matchbook, pen and chair. The ending-A cup tips, rolls off and shatters (Geometry Collection, 40–80 fragments, glaze stays on the outer faces), and the tea spreads into the felt as a darkening decal growing over 3 s.
  - The tea itself: a liquid surface with wobble driven by the cup's acceleration, a slosh height of up to 4 mm, a meniscus, and a refractive surface. The pour is a Niagara Fluids or ribbon stream with a splash on contact.
  - Ending A: Varga collapses through a physical-animation blend (0.4 s from the animation into ragdoll, with the strength of the active ragdoll easing to 0 over 1.5 s).
  - Steam (two plumes per cup) and cigarette smoke are Niagara volumetric fluids lit by Lumen. Dust motes in the lamp cone and rain on the window glass with refracting drops.
- Sound: see AUDIO; everything is spatialised with convolution reverb per room.

SHOT LIST AND BEATS (main path ≈ 3:40, Level Sequences for the scripted parts)
B1  0:00–0:20  Lobby, free walk. Receptionist (an original MetaHuman) says the colonel is waiting. Objective toast: "Report to Colonel Varga". The corridor door swings open on hinge physics with a creak.
B2  0:20–0:35  Scripted walk into the office. Control locks and the camera blends into the seated pose over 1.2 s. Varga is on the phone, half-turned away.
B3  0:35–1:05  He hangs up and pours two cups (a 0.9 s pour), then small talk.
B4  1:05–1:50  Dialogue choice 1: 4 options, 8 s timer, default = silence. Branching replies reconverge.
B5  1:50–2:20  The phone rings and Varga turns away for 9 s. [E] swap the cups (a two-handed animation, 1.1 s, with clink and saucer friction sounds), [Q] tip your tea into the plant, or do nothing.
B6  2:20–2:55  The matchbook slides across the felt. A slow push-in with a focus pull from Varga's eyes to the matchbook. Choice 2: accuse / deflect / bluff / drink.
B7  2:55–3:40  Endings: (A) he drinks the poison and collapses (physics as above); (B) you refuse; he draws a pistol; standoff, cut to black on the hammer click; (C) you drink: vision blurs and tunnels over 6 s, fail screen, "Retry from B4".
Then the end card: "Operation complete" and two original achievement toasts slide in from the right (0.35 s, held for 4 s).

CONTROLS (keyboard first)
WASD walk 1.4 m/s, Shift 2.2 m/s, acceleration 6 m/s², head bob 0.012 m. Mouse or arrow keys look, pitch clamp ±70°; seated: look-only, yaw ±55°. Dialogue 1–4 or ↑/↓ + Enter; E and Q context actions; Space skips a line; Esc pauses (Resume / Restart / Subtitles / Audio sliders / Graphics preset). Gamepad optional via Enhanced Input.

AUDIO
- VO: about 45 original lines. Record them with a real voice if the user supplies one. Otherwise use the most expressive open-weights TTS found in step 0 whose licence permits this use (check and log it), with distinct voices per character, emotion and pauses directed line by line, and render 3 takes per line, picking the best. 48 kHz/24-bit, −16 LUFS, light room-matched reverb.
- Foley (CC0 or synthesised, credited): footsteps on marble vs carpet vs rug, cloth rustle on every arm move, leather creak when sitting, porcelain on saucer, the pour, the rotary ring (2 s on / 4 s off), receiver handling, a lighter, rain on the glass, the shatter, the body fall, a pistol hammer.
- Ambience: lobby room tone through a convolution IR with RT60 1.8 s; office RT60 0.5 s, with a ticking clock at 1 Hz and distant traffic. Music: a low string drone swelling under B5–B7, ducked −8 dB under VO. MetaSounds plus Submix effects.

SUBTITLES AND HUD
Subtitles bottom-centre, 72 px from the bottom, max width 60%, "IBM Plex Sans" SemiBold at 20 px (1080p scale) with a soft shadow; speaker name in PALETTE speaker name. Timed from the audio, and a .vtt is exported. Choice list bottom-left with a draining timer bar. Toasts top-right, 320 px. An objective diamond over the office door fades within 3 m. All UMG, all original.

TECHNICAL
- Deliverables: the UE project (Content/, Config/, tools/*.py), blender/*.py for custom props, a packaged Windows Shipping build in Build/, NOTES.md and the verification/ folder.
- Graphics presets: Cinematic (everything above, 1440p, TSR, target 60 fps on an RTX 4080) / High (Lumen software ray tracing, groom LOD1, 30–60 fps on an RTX 3070) / Medium (Lumen at medium settings, no volumetric smoke, cards for the hair). Each lists what it cuts.
- Budgets at Cinematic: GPU ≤ 14 ms at 1440p on an RTX 4080; no hitch over 33 ms (PSO precache plus a shader warm-up during the title card); ≤ 10 GB VRAM. Profile with Unreal Insights and record the numbers in NOTES.md.
- A deterministic debug path: the console command `Scene.Jump B5 3.2` jumps to any beat and time; a fixed random seed for any runtime randomness.

AVOID
AVOID: CG-clean surfaces. Every hero material has roughness breakup, dust or wear; a uniform roughness value on any visible surface fails review.
AVOID: knife-sharp edges and perfect symmetry. Bevel every edge; rotate, offset and vary duplicated props (books, chairs, files) by 1–4°.
AVOID: flat or over-bright lighting. The office corners sit at 6–10% luminance with real lamp falloff; no fill lights without a motivated source.
AVOID: dead-eyed MetaHumans. Close-ups need eye darts, catchlights, lid follow and a moist meniscus; no stare held longer than 1.5 s.
AVOID: hands hovering near or through props. Use Control Rig contact for every grip; penetration under 2 mm at 4× slow-motion inspection.
AVOID: liquid, smoke or steam that looks like sprites. Use volumetric Niagara and a refractive liquid surface; no camera-facing cards in a close-up.
AVOID: auto-exposure pumping and TSR ghosting on the steam and the rotating cup. Lock exposure per room, and mark translucency to write velocity.
AVOID: copying any real game's script, characters, insignia, layout or HUD. Everything is original.

DEFINITION OF DONE
Ground truth: render the same 12 shots with the UE Path Tracer (4096 spp, denoised) at 1920×1080 into ref/: lobby wide, reception close-up, door, seated reveal, pour, cup macro, phone turn, matchbook slide, Varga close-up, ending A shatter, ending B pistol, end card. Also collect 6 real-world photo references (CC-licensed or the user's own) of a lamp-lit wood office, porcelain teacups and an aged face under tungsten light.
Run 3 review-and-fix rounds. In each round:
1. Capture the 12 shots in real time from the packaged build at Cinematic via Scene.Jump into verification/roundN/.
2. Compute SSIM and FLIP against the Path Tracer refs: SSIM ≥ 0.88 and mean FLIP ≤ 0.12 per shot by round 3. Compare the luminance histogram against the photo references: no clipped highlights except the bulb, black point ≥ 1% (not crushed).
3. Do a CG-tell audit. Look at each real-time shot at 100% and 300% crops, and list the 3 biggest things that betray it as CG (for example plastic skin, a missing contact shadow, a repeating texture, a floating cup, a light leak, an aliased cup rim, a hair clump). Fix them and log the before/after crops.
4. Head-to-head: put each shot next to the closest matching frame of the user's reference clip, and record in a table why yours is more realistic (material detail, light falloff, face, physics). If any shot is not clearly better on at least 3 of those 4 axes, it fails.
5. Physics checks at 4× slow motion: the cup shatter, the tea spreading, the ragdoll fall, the cloth, the hand grips. No popping, jitter, interpenetration or lingering pose.
6. Scripted keyboard playthroughs of all three endings and every option. Check that VO, subtitles and lip-sync start within 80 ms of each other, and that every toast appears.
7. Performance: the GPU frame time and hitch budgets above are met at Cinematic, and High holds ≥ 30 fps on the lower card. Zero warnings in the output log during a full playthrough.
Fix every failure and repeat. Deliver the side-by-side image grids (real time | Path Tracer | reference clip), the NOTES.md tables, a 1440p60 capture of each ending (Movie Render Queue, the same camera as the gameplay), and a one-line result per check.
```

## Follow-up revisions

```text
If Varga's skin looks waxy or plastic in the close-ups: raise the subsurface profile's scatter radius 1.2 cm, add a 0.35-strength micro-normal tiling at 18×, lower the specular lobe-2 roughness to 0.32, and add a cavity map darkening the pores by 20%.
```

```text
If the office looks like a game rather than a photo (FLIP > 0.12 on shots 4–9): remove every unmotivated light, raise the Lumen final gather quality to 4 and the scene detail to 2, add 0.3 opacity dust on the horizontal surfaces, and add a 1–4° random rotation to every duplicated prop.
```

```text
If the physics moments feel fake (ending A, the pour): raise the Chaos substeps to 4 at 120 Hz, give porcelain a density of 2.4 g/cm³ and restitution 0.15, and spawn 6–10 tea droplets with surface tension on the shatter.
```

Best run in: Opus 5.5 at high effort in a long Claude Code session on the user's own Windows PC with an RTX GPU, Unreal Engine 5.5 and Blender installed. The photoreal path relies on hardware ray tracing and many hours of editor automation and render passes, which a cloud container can't do.
