# Pitfalls and fixes

Every real problem hit while building this, what caused it and what fixed it. New entries are added as they happen.

## Disk and memory

**The system drive filled to 0 bytes mid-build.** C: had about 20 GB free, and the Unreal shader cache, TTS model downloads and Blender temp files all default to it. An FBX export failed with "no space left", and Windows' page file lives on C: too.
*Fix:* move everything heavy to the big drive: engine, project, derived-data cache, model weights, Python environments, temp folders and renders. Set `TMP`/`TEMP` for every job. Check free space before any big job.

**Out of commit memory with 32 GB of RAM.** With the page file on a nearly full C:, there was only about 9 GB of commit headroom.
*Fix:* the same as above. Keep big models out of RAM when idle.

## GPU and lanes

**A resident TTS model crashed Unreal at startup** (`D3D12 CreateHeap failed`). A voice-generation process kept about 11 GB of VRAM loaded between jobs.
*Fix:* a shared GPU lock. Every heavy step runs in its own process, takes the lock, and exits when done so its VRAM is truly freed.

**The lock let two lanes onto the GPU at once.** The lock was re-entrant for the same lane name. A second audio job was let in while the first one held the lock, so when the first one released it, the lock showed as free while the second job was still running, and the Unreal lane walked in.
*Fix:* re-entry is allowed only within the same process (the same PID).

**One lane starved another for an hour.** The audio pipeline released the lock and re-acquired it within milliseconds for its next step, while the props lane polled every 15 s and never won. Ten prop renders queued up without a single run.
*Fix:* a first-come-first-served queue: waiters hold ticket files that are refreshed every poll, and only the oldest live ticket may take a free lock. Lanes also hold the lock for a batch (up to about 30 minutes) instead of a single render.

**The fix for the bug above caused a deadlock.** A lane took the lock from the command line, forgot to release it, and then asked again for its next step. Re-entry was now blocked, so the lane waited on itself for 75 minutes while nobody used the GPU, and every other lane queued behind it.
*Fix:* a request from a lane that already holds the lock from another process now fails immediately with "already holds the lock; release first", instead of waiting or silently re-entering. A lock whose owner process has died is the first thing to check when a queue stalls.

**Stopping a background job left its child waiting for the lock.** Killing the shell didn't kill the Python process blocked inside `acquire`, so its ticket stayed in the queue.
*Fix:* stop the orphan by its PID and delete its ticket. Tickets also expire after 2 minutes without a refresh.

## Shell and scripting

**Editing a shell script while it runs breaks it.** The shell reads a script in chunks as it executes, so inserting a line shifted the byte offsets, and the running copy hit `syntax error near unexpected token ';'`. It had already taken the GPU lock, so the lock was left held.
*Fix:* never edit a script while a copy of it is running. Release a lock that a crash left behind.

## Unreal Engine 5.8

**`new_level` fails with "An asset already exists at this location"** right after the map was deleted in the same editor session. The deleted package stays registered.
*Fix:* if the map exists, load it and destroy its actors, then rebuild in place. Only call `new_level` when the map has never existed.

**The editor quits before a Movie Render Queue render starts.** When run with `-ExecutePythonScript`, the editor exits as soon as the script returns, but the render is asynchronous.
*Fix:* call `unreal.EditorPythonScripting.set_keep_python_script_alive(True)`, and quit from the render-finished callback.

**Spawning actors from the Python commandlet doesn't work.** The commandlet has no editor world.
*Fix:* run the build scripts in the full editor (`UnrealEditor-Cmd -ExecutePythonScript=...`), and quit at the end.

**Collision hulls didn't import through Interchange.**
*Fix:* use the legacy FBX importer for meshes with `UCX_` hulls (`Interchange.FeatureFlags.Import.FBX 0`).

**Property names differ from what older docs say.** The fog setting needed is `enable_volumetric_fog`.
*Fix:* check property names against the 5.8 headers or by probing the object in the editor, not from memory or older tutorials.

**The editor segfaults on exit after saving** (exit code 139). The map is saved correctly. *Not yet investigated*; the build scripts check the saved result rather than the exit code.

**Shipping builds have no console and no CSV profiler** in 5.8 by default, but the verification needs `Scene.Jump` and profiling from the packaged build.
*Fix (planned):* package a Test configuration for the verification captures, or enable the console and CSV profiler in the Shipping target.

**The first checkpoint still was dark and blurred.** The camera sat behind the player chair's backrest.
*Fix:* move the camera forward and focus on the subject. Always look at the first still before trusting a scene.

## Blender

**A boolean removed nothing, and the dial rendered blank.** The flared cutters came out of the Screw modifier inside-out (negative volume), so the exact boolean treated them as empty.
*Fix:* recalculate outward normals before every boolean and export, and print each export's signed volume as a check.

**A collision hull came out as a 125,000-face broken mesh.** Lathed parts put hundreds of points exactly on circles and discs, and quickhull chokes on coplanar points.
*Fix:* weld the point cloud to a voxel grid and jitter it by 1 micron with the fixed seed before running the hull.

**A bevel on boolean hole rims caused starburst shading streaks.**
*Fix:* give the cutter its own 1 mm round-over, so the boolean leaves rounded rims and no bevel pass is needed afterwards.

**Smooth shading across a union seam drew a bright line** (it only showed in the 300% crop).
*Fix:* mark the seam sharp.

**Look-dev that lies:** a 2700 K lamp with no white balance turned everything orange; a breakup map that was too coarse made gold glitter like sand; a fingerprint scan at full strength read as dusty plastic.
*Fix:* balance to a tungsten white point, scale the wear maps to real sizes (prints about finger-sized), and keep scan strengths subtle.

## Git

**A push hung forever with no output.** Git's credential manager was waiting for a sign-in window that nobody could see from an agent's shell.
*Fix:* use the already-signed-in GitHub CLI as the credential helper for that push: `git -c credential.helper= -c 'credential.helper=!gh auth git-credential' push`. Always put a timeout on network commands that an agent runs.

## Downloads and installs

**Official download hosts refused the connection** (the Blender mirror returned 403; winget's stored link for Visual Studio returned "500 Domain Not Found").
*Fix:* use the official alternative mirror or installer, and verify the SHA-256 against a trusted manifest.

**Hugging Face downloads fail on Windows with WinError 1314** (symlinks need admin rights).
*Fix:* `huggingface_hub.file_download.are_symlinks_supported = lambda *a, **k: False` before downloading.

## Voices

The voice pitfalls are in [VOICE.md](VOICE.md#pitfalls).

## Don't let the voice generator grade itself
The same-voice gate used the TTS model's own speaker embedding. It scored eight lines 0.97–0.99 while a listener heard a different man on every line. An independent speaker model (ECAPA, speechbrain) told the truth at once: takes cloned from one approved clip scored 0.74–0.90 against it, and takes designed fresh from a text description scored 0.58 or lower. Judge identity with a model that didn't make the audio (method from the `voice-likeness-eval` skill), and anchor a character to one approved take instead of re-describing the voice on every line.
