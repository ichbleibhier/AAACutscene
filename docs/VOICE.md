# Making AI voices sound like actors

The scene has 42 lines across four characters, and the villain, Colonel Varga, carries most of them. The goal is that the voices sound like real actors, not TTS. No real person's voice is cloned: every voice is designed from a text description.

## Models

| Model | Licence | Used for |
|---|---|---|
| Qwen3-TTS 1.7B VoiceDesign | Apache-2.0 | Designing a voice from a text description, and performing lines directly from a persona plus a direction |
| Qwen3-TTS 1.7B Base | Apache-2.0 | Performing lines by cloning a designed reference clip; its speaker encoder measures whether two clips sound like the same person |
| Chatterbox (Resemble AI) | MIT | A second engine: TTS with an "exaggeration" control, and voice conversion (keeps a take's performance and replaces its timbre). Its output carries an inaudible Perth watermark. |
| Whisper large-v3-turbo | MIT | Speech recognition to reject takes with wrong, missing or extra words |

Licences were read from each model card. Qwen outputs 24 kHz, so its 48 kHz masters have nothing above 12 kHz.

## The pipeline

1. **Write the script with direction.** Each line has the text, a TTS spelling with punctuated pauses, an acting direction, a register (warm, cold, curt, failing…) and the traits to rank by (slow, quiet, a pause before a given word, lively pitch).
2. **Design the voice.** VoiceDesign renders 8–10 candidate reference clips per character and register from a persona and a register direction. VoiceDesign changes the voice on every call, so a *master* candidate is chosen per character by ear, and every other register is cast as the candidate closest to that master by speaker embedding.
3. **Render takes from several sources** for every line:
   - *Base:* cloned from the register's reference (3 takes).
   - *Direct:* VoiceDesign performs the line from the persona and the line's direction (10 candidates; only those measuring as the same actor are kept).
   - *Chatterbox:* TTS from the master reference at a chosen exaggeration, plus voice conversion of the Qwen takes.
4. **Pick takes.** Whisper transcribes every take, and any word error rejects it. A take whose speaker similarity to the master is below 0.97 is rejected as "voice drift". Among the survivors, the score rewards similarity and the traits the direction asks for, and penalises runaway length, over-long gaps and noise after the last word. The per-character source preference comes from listening tests (below).
5. **Master** to 48 kHz, 24-bit, −16 LUFS (two-pass loudness normalisation), dry. The phone voice is band-passed. Room reverb is added in Unreal.
6. **Subtitles** are timed from the picked takes.

## The listening loop

An agent can't hear. Measurements (similarity, word errors, pauses, pitch spread) catch broken takes, but only a human ear judges acting. So every round ends with short, labelled A/B clips sent to the director (the user), and each verdict changes the pipeline. To keep the comparison clean:

- Number each version with beeps (1 beep, 2 beeps…), and send **one file per line** so verdicts don't get mixed up.
- Say which engine is which in plain words. "Qwen" and "Chatterbox" mean nothing to a listener.
- Loudness-match every clip and guard the peaks, so the louder or clipped version doesn't win by accident.

What the rounds found for the villain:

| Round | Verdict | Change |
|---|---|---|
| 1 | Voice B is "more villainous but not so realistic"; it needs to be far more expressive | B became the master; directions were rewritten with acting detail (relish, rasp, breaths, dynamic swings, long pauses) |
| 2 | Cold line: cloning from a theatrical reference won, but the name sounded wrong. Chuckle line: the direct performance was "very realistic". Warm line: acted well but "doesn't sound like the same actor", "out of breath like an old man" | Added the identity gate (the drifted take measured 0.961 similarity); phonetic spelling for the name; the warm direction says "vigorous, not frail" |
| 3 | Chatterbox at medium exaggeration was best on the quiet threat (strong sounded angry); Qwen kept the best emotion but sounded "more electronic" | Chatterbox medium added as a source; voice conversion added to fix the electronic sound and the "old man" timbre |
| 4 | Direct performance won both lines; voice conversion didn't beat it; "sit, sit" too slow; **accents inconsistent: some takes accented, others American** | Direct takes preferred for this character; the persona now demands one specific accent and "never American"; a brisk direction for the repeated word |

## Pitfalls

**A vague accent drifts.** "A faint Central European accent" let each take pick its own accent, and some came out American. Name one accent precisely, describe its features (rolled r's, rounded vowels) and say what it must never be.

**Voice-design models change the speaker on every call.** Design many candidates, pick a master by ear, and gate every take by speaker-embedding similarity to the master. A similarity around 0.96 was already audible as "a different actor"; 0.975 and above held.

**Directing "old" produces "frail".** Asking for a 58-year-old with a smoker's voice made some takes breathless and weak. Say "vigorous, in full command of his voice" alongside the age.

**Commas become slow pauses.** "Sit, sit." was read as two separate, slow words. Hyphenate words that should run together ("Sit-sit") and say "quick, rattled off" in the direction.

**Invented names get mispronounced.** Spell them phonetically in the TTS text only ("Lookas"), and teach the speech-recognition check that alias, so the word check still passes.

**More exaggeration isn't more acting.** Chatterbox at the strongest setting turned quiet menace into anger. The medium setting won.

**Measurement isn't quality.** The pipeline can prove a take has the right words and the right voice, but not that it's acted well. Keep the human A/B loop.

**"Slow" and "quiet" in every direction make a plodding, fading voice.** Measured against real performances, the villain spoke at 2.9–3.5 syllables per second (the actors: 4.3–4.7). His voice dropped 15–17 dB at every phrase end (actors: 5–6 dB, heard as "out of breath"). 100% of his phrase ends fell (actors: 60–67%), and every pause was the same length at a comma. Direct "conversational pace, slowing only on the key word", vary the pause marks (a dash for a catch, an ellipsis for a loaded silence, placed before the key word), and ask for a voice that stays full to the end of each phrase.

**Re-scoring can't fix a direction problem.** Adding the reference scores to take picking changed only 2 of 8 picks: every take of a line shared the same faults. Fix the direction, then pick.

## Reference atlas

To give the take picker real targets, a private reference set of acclaimed game performances is being measured: older, accented, quietly menacing characters, real chuckles, and dying moments. It measures pace, pause spread, pitch range, sentence-end contours, loudness swings, breaths and laughs, rasp, and accent stability. The clips are used only for measurement: they're never cloned, imitated or published, and they're not in this repo. The derived target ranges feed the take scoring, so takes with TTS tells (even pacing, uniform pauses, flat sentence ends, trailing off) get penalised automatically.

The detectors for breaths, laughs and coughs failed a hand check (precision 10–25%), so they're reported but not scored. Clips with under 5 s of clear speech were excluded, which left 26 of 30. The references are 17–55 s excerpts and our takes are 4–10 s single lines, so metrics that grow with length (the longest pause, the loudness range) are biased against short takes, and their weights are kept low.
