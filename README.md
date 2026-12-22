# pyAhoTTS-Iparrahotsa

<!-- agent-hint
covers: what pyahotts_iparrahotsa does, how to install it and how to run it
source: pyahotts_iparrahotsa/__init__.py, setup.py
generated: no
verify: python -c "from pyahotts_iparrahotsa import AhoTTS; t=AhoTTS(); assert t.get_phonemes('Hau eta hori.', ipa=True) == [['h', \"'a\", 'w'], ['e', 't', 'a'], ['h', \"'o\", 'ɾ', 'i']] and t.get_phonemes('bürü', ipa=True) == [['b', 'y', 'ʁ', 'y']] and len(t.get_tts('Kaixo!')) > 0"
see: docs/index.md
-->

`pyahotts_iparrahotsa` is a Python binding for [AhoTTS_Iparrahotsa](https://github.com/aholab/AhoTTS_Iparrahotsa), the text-to-speech engine for Northern (continental) Basque from the Aholab Signal Processing Laboratory, University of the Basque Country (UPV/EHU). It gives you audio and phoneme transcriptions. The engine pronounces `h`, reads `ü` as `/y/` and has a uvular `/ʁ/`. It is for Basque only.

For Southern Basque and Spanish, use [pyAhoTTS](https://github.com/TigreGotico/pyAhoTTS).

## Install

```bash
uv pip install --prerelease=allow pyahotts_iparrahotsa
```

The wheel holds the engine for Linux `x86_64`, one voice and the dictionary. On another platform, [build `libhtts`](docs/building.md).

## Quickstart

```python
from pyahotts_iparrahotsa import AhoTTS

tts = AhoTTS()
tts.get_tts("Kaixo, ongi etorri!", wav_path="eu.wav")
print(tts.get_phonemes("Hau eta hori.", ipa=True))
```

```text
[['h', "'a", 'w'], ['e', 't', 'a'], ['h', "'o", 'ɾ', 'i']]
```

Give `get_tts` one sentence in each call. [Usage](docs/usage.md#limits) explains why.

## Documentation

| Page | What you get there |
| :--- | :--- |
| [Index](docs/index.md) | The reading order of all pages |
| [Usage](docs/usage.md) | The class, installation and limits |
| [Phonemes](docs/phonemes.md) | The phoneme output and the Northern phones |
| [Architecture](docs/architecture.md) | The binding and the C engine |
| [Building](docs/building.md) | How to build `libhtts` |
| [Versions](docs/versions.md) | Which engine this package holds |
| [Testing](docs/testing.md) | The tests and the golden fixtures |
| [Licensing](docs/licensing.md) | The licences and the credits |

## Licence

`LICENSE` and `setup.py` declare GPL version 3, the latter as GPL-3.0+. AhoTTS states GPL-3.0+ for the engine and CC BY-SA 3.0 for the voice and linguistic data. See [Licensing](docs/licensing.md).

## Credits

The engine is by Aholab (UPV/EHU). The `ctypes` binding and the transcription patch follow [pyAhoTTS](https://github.com/TigreGotico/pyAhoTTS).
