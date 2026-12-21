# Roadmap

## Local speech server

`js/adapters.js` documents a planned local speech server, so speech-to-text and speech can run on a machine on the
same network instead of (or as well as) the engines in the page.

Planned protocol:

- Speech to text: stream or `POST` 16 kHz mono audio to `{url}/stt` → `{"text": "...", "final": true}` (for example faster-whisper).
- Speech: `POST {"text": "...", "voice": "af_heart"}` to `{url}/tts` → `audio/wav` (for example Kokoro), played in an `<audio>` element.

On-device Whisper already covers speech-to-text without a server. A local server would still help on slow phones and
for better voices. The Settings field **Local server URL** is shown disabled until this exists.
