# The Second Cup: building an AAA-grade cutscene with AI agents

An original, photoreal, first-person interactive cutscene made in Unreal Engine 5.8. It is set in 1981 in an invented Eastern Bloc ministry: a mole-hunter is called into a colonel's office, tea is poured, a phone call interrupts, and one cup is poisoned. The player can swap the cups, tip the tea away, accuse or bluff, and the scene branches to three endings.

This repo documents **how it's being made**: the pipeline, the tools, how the work is split between several Claude Code agents running in parallel on one home PC, and **every pitfall hit along the way** and how it was fixed. The game project itself (Unreal content, textures, audio) is not in this repo.

| | |
|---|---|
| The brief | [`PROMPT.md`](PROMPT.md): the full spec, including the definition of done |
| How it's built | [`docs/PROCESS.md`](docs/PROCESS.md) |
| What went wrong | [`docs/PITFALLS.md`](docs/PITFALLS.md) |
| Making AI voices sound like actors | [`docs/VOICE.md`](docs/VOICE.md) |

## Status

The project is in progress. This table is updated as the work moves on; anything not measured is reported as not measured, never as passed.

| Area | State |
|---|---|
| Setup and skills | Done (UE 5.8.4, Blender 4.2 LTS, Python 3.11, ffmpeg, VS 2022, 18 agent skills) |
| Script | 42 lines, three endings |
| Hero props (Blender) | Teacup and saucer, brass teapot, rotary phone done; ashtray at v1; desk, chairs, books, pen, folder, matchbook, lamp, window, painting, emblem, flag and door in progress |
| Environments (Unreal) | Office blockout builds from script; 33 CC0 4K texture sets imported; Substrate materials being built |
| Characters, animation, physics, gameplay | Not started |
| Audio | Foley, ambience, room impulse responses and drone built; the villain's voice is in its third directed round |
| Verification (Path Tracer refs, SSIM/FLIP, playthroughs, profiling) | Tooling built and unit-tested; not yet run on real renders |

## The machine

One Windows 11 PC: RTX 3060 (12 GB), 32 GB RAM, a nearly full C: drive and a large E: drive. The brief assumes an RTX 3080 or better. How the plan was adapted to the 3060 is in [PROCESS.md](docs/PROCESS.md#hardware).

## Rules the project follows

- Everything is original: characters, script, insignia, layout and HUD. No real game's scene is recreated.
- Textures and sounds are CC0 or self-made, and credited in the project.
- The voices are designed from text descriptions with open-weights TTS models. No real person's voice is cloned.
- Everything renders locally. Every build step is a re-runnable script.
