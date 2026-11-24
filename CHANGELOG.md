# Changelog

## v7 — 25 Oct 2026

Updating to v7 clears a saved caption name that isn't one of your wake words, so the reply label matches what you call it.
(Settings → **Name**; left empty, the label is the first wake word, capitalised.)

- Optional on-device natural voice (Kokoro), with a speed check that falls back to the system voice
- Automatic best system voice, plus **Preview voice**
- A camera snapshot can go with every question, and the prompt tells Claude whether a picture is attached
- Saying the wake word alone is recognised from a steady interim result (helpful on iPhone)
- Safer camera grabs on iPhone
- Service worker cache `desk-buddy-v7`

## v6 — 25 Oct 2026

- Wake words can appear anywhere in the sentence, and you can list several
- Saying the wake word alone plays a chime and opens an 8 s follow-up window
- Sound-alike matching for short names such as "Buddy"
- Interim Web Speech results count, including WebKit result handling
- Faster restart in continuous recognition, and wake-rule diagnostics

## v5 — 25 Oct 2026

- More forgiving wake-word matching, with an on-screen hint when the wake word wasn't heard
- "Require the wake word" setting
- Android voice playback: unlock on Start, timeouts, and fallback if a saved voice is missing
- Claude errors are spoken and shown
- Interim-only recognition results are used as the transcript
- A watchdog returns stuck "thinking" or "speaking" states to idle

## v4 — 25 Oct 2026

- Sphere face (replaces the earlier Round ball)
- On-device Whisper
- Web Speech fallbacks and the diagnostics strip
- Camera on at start by default

## Earlier — 25 Oct 2026

- First release of the browser desk companion
- Fixes for microphone beeps and the app hearing itself
- Round ball face
