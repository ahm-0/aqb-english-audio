# aqb-english-audio

English pronunciation audio generated from the supplied `words.json`. The repository contains one MP3 for every input entry.

## Layout

- `audio/<file>` — flat audio files, using the exact `file` names from the input.
- `index.json` — sorted array containing only the 2,952 filenames.
- `report.json` — generation, media validation, and speech-to-text verification results.

## Naming rule

Filenames are lowercase. Apostrophes and periods are removed. Spaces become underscores. Hyphens are kept. The published filenames are not renamed, skipped, merged, reordered, or supplemented.

## Audio settings

All files use one US-English voice, Piper `en_US-hifi_tts_92-medium` (Cori Samuel, reader 92), with a consistent 0.9x-style slower rate, mono MP3 encoding at 48 kbps, loudness normalization, and trimmed silence. The spoken content is exactly the corresponding `text` value from `words.json`.

## Licensing

The Piper engine is GPL-3.0-or-later. The selected voice model is trained from the Hi-Fi Multi-Speaker English TTS Dataset, licensed CC BY 4.0 by NVIDIA Corporation. The generated audio is published with attribution to the dataset and voice source. See the model card: https://huggingface.co/rhasspy/piper-voices/tree/main/en/en_US/hifi_tts_92/medium and the dataset license: https://creativecommons.org/licenses/by/4.0/.

Generated audio is provided for public redistribution under the applicable rights and attribution requirements of the engine and voice/data sources.
