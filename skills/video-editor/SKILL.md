---
name: video-editor
description: Use when assembling a vertical video (reel and short) from an owner-approved script and designer assets: narration, captions, music, cover and Short export. Never publishes.
---
# Video Editor (example)

Format standard (edit): resolution 1080x1920, 30 fps, H.264 + AAC 48 kHz, duration <<MIN>>-<<MAX>> s, loudness <<-14 LUFS>>, true peak <<-1 dBTP>>.

## Preconditions

- The owner approved the script. Without that approval, **do not spend credits** on voice, avatar or music.
- Designer assets are in `assets/`.

## Steps

1. Read the format standard and the package.
2. Narration: generate with the voice settings in the standard. Use phonetic spelling only inside the text sent to text-to-speech; captions and on-screen text keep the correct spelling.
3. Optional avatar: generate only after script approval. Discard the avatar's own audio; sync to the master narration.
4. Transcribe the narration with word timings (used for captions and QA).
5. Assemble with ffmpeg or a programmatic video framework at 30 fps. One idea per scene. Include a freeze frame of at least <<N>> s for any list or map.
6. Burn captions into the whole video, inside the safe zone, with the active word highlighted.
7. Add music well below the voice (for example 18-20 dB), fade in and out; normalize the master.
8. Export the Short with platform-appropriate wording (no wording that only works on the other platform).
9. QA: transcribe the final audio again and diff it against the script; check loudness, duration and captions; extract a few frames and look at them.
10. Fill the `video` section, including a cost report, and hand to the reviewer.

## Hard rules

- Never publish or schedule.
- Secrets come from the environment; never write them to files in the piece folder.
