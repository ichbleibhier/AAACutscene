# How it's built

## The approach in one paragraph

The brief ([`PROMPT.md`](../PROMPT.md)) asks for a frame that could pass for a film photograph. That's only reachable by stacking many unglamorous steps, each checked: measured materials with wear, physically based light, real camera behaviour, physics that holds up at 4× slow motion, and voices that sound performed. Every step is a script that can be re-run, so a fix is a code change rather than a manual tweak. "Photoreal" is checked against Unreal's own Path Tracer and real photographs, not by eye.

## Step 0: skills and setup

Before building anything, the agent searched a public skills registry for each topic in the brief (Unreal automation, MetaHuman, Blender, Niagara, Chaos, audio, TTS, lip-sync, image metrics) and installed 18 skills with a reasonable reputation. These are packaged instructions an agent loads before working in an area. Topics with no trustworthy skill (MetaHuman, TTS, image metrics) were handled from the engine docs and small custom scripts instead. Every skill used, and what for, is logged in the project's notes.

Tools: Unreal Engine 5.8.4 (it ships Epic's MCP server, which lets an agent drive the live editor), Blender 4.2 LTS, Python 3.11, ffmpeg and Visual Studio 2022. The newest engine was chosen over the brief's "5.5+" because of that MCP server and because the installed Unreal skills target 5.8 APIs.

## Hardware

The brief targets an RTX 3080, with a 4080 for the top preset. The PC has a 3060 (12 GB). The decision was to plan around it rather than stop:

| Brief | On the 3060 |
|---|---|
| Cinematic preset at 60 fps on a 4080 | Kept, but only for offline Movie Render Queue capture. Its real-time budget is reported as "can't be measured here". |
| High preset on a 3070 | The main real-time target: 1440p output with TSR, Lumen hardware ray tracing, ≥ 30 fps |
| Path Tracer refs at 4096 spp | Only for the final round (an overnight job); 1024 spp with the denoiser for rounds 1–2 |

## Parallel lanes

The work runs as several Claude Code sessions at once, on the same PC:

| Lane | Model | Does |
|---|---|---|
| Coordinator | Opus | Judgement calls: casting and directing voices, take picks, reviewing renders, assigning work, fixing shared infrastructure |
| Props | Sonnet | Hero props in Blender: model, look-dev render, audit, fix, export |
| Unreal | Sonnet | Rooms, materials, lighting and checkpoint stills in Unreal |
| Bulk helpers | Haiku | Mechanical jobs: batch conversions, downloads, tables |

The routine lanes run on cheaper models, and the most capable model is kept for decisions where quality depends on judgement. Each lane writes its own log, and the coordinator checks the results instead of trusting the reports.

### Sharing one GPU

Three lanes sharing a 12 GB card will crash each other: an idle TTS model holding 11 GB once made Unreal fail at startup. Every step that needs more than about 1 GB of VRAM takes a file lock first and frees its VRAM when it releases. The lock is a small Python script:

- The lock is a file created atomically, and a lock older than 3 hours counts as stale.
- **Waiters queue first come, first served.** Each waiter keeps a ticket file that it refreshes every few seconds; only the oldest live ticket may take a free lock. Without the queue, a lane that releases and immediately re-acquires starves everyone else (see [PITFALLS.md](PITFALLS.md#gpu-and-lanes)).
- A lane holds the lock for a batch of work (up to about 30 minutes), then releases it so others get a turn.
- Each heavy step runs in its own process, so its VRAM is truly freed when it exits.

## Props (Blender)

Each hero prop is a headless Blender script that builds the mesh, exports an FBX with collision hulls, and renders a look-dev preview:

1. **Geometry from real measurements.** Round parts are a measured profile revolved and subdivided. Tubes are swept along a path with parallel-transport frames. Hard surfaces get a bevel and then subdivision. Every edge gets at least a 1 mm round-over, because knife edges read as CG. Randomness uses a fixed seed.
2. **Collision hulls** (`UCX_` meshes) are computed with quickhull and checked by a preflight script before the export is allowed.
3. **A look-dev render** on a standard stage: one 2700 K lamp balanced to tungsten, a dim dusk window for reflections, no fill light, Cycles with denoising.
4. **A CG-tell audit.** Look at the render at 100% and at a 300% crop, and write down the three things that most betray it as CG. Fix them, re-render, and log the before and after. Typical finds: a uniform roughness, missing wear, a part that reads as a primitive, a shading streak from a boolean.
5. **Wear on every hero surface,** from CC0 scans (fingerprints, smears, surface imperfections): roughness breakup on brass and bakelite, a chipped glaze near a cup handle, dust in the recesses.

## Environments (Unreal)

Everything is built by Python scripts run in the editor (`UnrealEditor-Cmd -ExecutePythonScript=...`):

- **Rooms** at the brief's real sizes (an office of 6 × 7 × 3.4 m, a corridor of 8 m, a lobby of 9 × 14 × 5.2 m).
- **Materials:** Substrate, built from CC0 4K scans (ambientCG, Poly Haven), with albedo kept in the physical range 0.04–0.9 and a roughness breakup on everything.
- **Light in physical units:** a 60 W bulb is about 800 lm at 2700 K with an IES profile, plus a dusk window and sky at 6500 K. Exposure is locked per room (the lobby at EV 9, the office at EV 5.5), so it never pumps mid-shot. There are no unmotivated fill lights, and the office corners sit at 6–10% luminance.
- **Camera:** a Cine Camera with real focal lengths, f/2.8 depth of field, a 180° shutter, gentle grain and a little handheld noise.
- **Checkpoint stills** go through Movie Render Queue, which waits for shaders and streaming before it writes. Each milestone gets a still and a CG-tell audit.

## Audio

- **Foley and ambience** are built from CC0 recordings and synthesis by scripts: footsteps on marble, carpet and rug, porcelain, the pour, the phone ring cadence, the rain, the shatter.
- **Room acoustics:** impulse responses for each room are generated and measured (an RT60 of 1.8 s in the lobby, 0.5 s in the office). In Unreal, the dry voice and Foley go through convolution reverb per room.
- **Voices:** open-weights TTS with a directed, take-based process like a real session. See [VOICE.md](VOICE.md).
- **Subtitles** are timed from the real take durations and exported as WebVTT.

## Verification (the definition of done)

The verification is written in the brief and built before the content, so it can't be fudged:

- **Ground truth:** 12 shots rendered with Unreal's Path Tracer, plus 6 real photographs (a lamp-lit wood office, teacups, an aged face under tungsten light).
- **Three review-and-fix rounds.** Each one captures the shots in real time from the packaged build, then computes SSIM (≥ 0.88) and FLIP (≤ 0.12) against the Path Tracer, compares luminance histograms (no clipped highlights, no crushed blacks), audits CG tells at 300%, checks the physics at 4× slow motion, plays every branch from the keyboard, and profiles performance.
- **Honest reporting:** a check that wasn't run, or can't be run on this machine, is reported as such and never marked as passed.

The metric tools were unit-tested on synthetic images first. Two findings from that: film grain alone can drop SSIM to the threshold, so grain and handheld noise are turned off for the comparison renders, and FLIP is lenient on blur, so SSIM is the metric that catches it.
