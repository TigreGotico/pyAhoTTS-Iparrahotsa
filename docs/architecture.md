# Architecture

<!-- agent-hint
covers: how the Python binding and the C engine fit together
source: pyahotts_iparrahotsa/__init__.py, src/htts_wrapper.cpp
generated: no
verify: grep -q 'transcribe_text' src/htts_wrapper.cpp && grep -q 'PhTIparralde' src/htts_wrapper.cpp
see: building.md
-->

This page is for a person who changes the binding or the engine. The package is a `ctypes` layer over `libhtts`, which is compiled from the sources in `src/`. The engine is for Basque only and has no Spanish sources.

```mermaid
flowchart LR
  A[your code] --> B[AhoTTSIparrahotsa] --> C[ctypes] --> D[libhtts]
  D --> E[linguistic front end] --> F[HTS acoustic engine] --> G[AhoCoder vocoder] --> H[waveform]
  E --> I[phonemes]
```

## Python side

The class loads `libhtts` with `ctypes.cdll`, declares the C prototypes and encodes text as cp1252. It converts the returned `c_short` buffer to NumPy `int16` and writes the WAV file.

## C API

`src/htts_wrapper.cpp` exports these functions:

| Function | Effect |
| :--- | :--- |
| `create_tts(data_path, lang)` | makes an engine, loads the dictionary and the voice, and sets `PhTIparralde=yes` |
| `synthesize_text(tts, text, data_path, lang, &samples, &len)` | text to `int16` samples |
| `transcribe_text(tts, text, data_path, lang)` | text to SAMPA, one word on each line |
| `free_samples`, `free_string` | free the buffers of the engine |
| `destroy_tts(tts)` | frees the engine |

`transcribe_text` runs the linguistic stage and stops before synthesis. No voice model loads on this path, so the destructor clears the HTS engine only when synthesis initialized it. The transcription patch (`pho2sampa`, `transcribe_*`) is the one of pyAhoTTS.

## Data

```text
data_tts/
  dicts/   eu_dicc.dic
  voices/  aholab_eu_female/
```

Set `data_path` to use another dictionary or voice.

---
[← Phonemes](phonemes.md) · [Home](index.md) · [Building →](building.md)
