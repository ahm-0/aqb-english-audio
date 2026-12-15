# aqb-english-audio

English pronunciation audio for the 2,952 vocabulary entries in `index.json`.
The repository contains one MP3 for every entry, using the exact filenames
from `index.json` (unchanged from the previous version).

## Layout

- `audio/<file>` — flat audio files, using the exact `file` names from the input.
- `index.json` — sorted array containing only the 2,952 filenames.
- `report.json` — generation, media validation, and speech-to-text verification results.

## Naming rule

Filenames are lowercase. Apostrophes and periods are removed. Spaces become
underscores. Hyphens are kept. The published filenames are not renamed,
skipped, merged, reordered, or supplemented. Spoken text is reconstructed
from the filename (underscores become spaces), with contractions and
abbreviations restored where the filename drops them (e.g. `cant.mp3` is
spoken as "can't", `cv.mp3` as "C V", `etc.mp3` as "etcetera",
`oclock.mp3` as "o'clock").

## Audio settings

All files use one US-English voice, Piper `en_US-amy-medium`, synthesized at
length-scale 1.2 (slower than the voice's default rate, for clear
educational listening), with silence trimmed and a small pad kept at both
ends, loudness normalization to -16 LUFS (true peak -1.5 dB), and mono MP3
encoding at 64 kbps, 22,050 Hz.

## Licensing

The Piper engine is GPL-3.0-or-later. The `en_US-amy-medium` voice comes
from the Mimic 3 Voices project by MycroftAI; its model card in
rhasspy/piper-voices lists the dataset license as CC BY-SA 4.0
(https://creativecommons.org/licenses/by-sa/4.0/). The generated audio is
published with attribution to the Mimic 3 Voices / MycroftAI dataset and
the Piper project, under the applicable rights and attribution requirements
of the engine and voice/data sources. Note: Piper's commercial-use
documentation does not list the amy voice among voices whose entire
training chain is documented as permitting commercial use, so check the
current model card before commercial redistribution.
