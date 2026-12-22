# pyAhoTTS-Iparrahotsa documentation

<!-- agent-hint
covers: the reading order of the docs and one line for each page
source: docs/
generated: no
verify: diff <(ls docs/*.md | grep -v index.md | xargs -n1 basename | sort) <(grep -o '([a-z0-9-]*\.md)' docs/index.md | tr -d '()' | sort -u)
see: ../README.md
-->

`pyahotts_iparrahotsa` gives Python programs speech synthesis and phoneme transcription for Northern Basque.

| Property | Value |
| :--- | :--- |
| Language | Northern Basque (`eu`) |
| Audio | 16-bit mono PCM at 16 kHz |
| Phonemes | SAMPA or IPA, one list for each word |
| Input encoding of the engine | WINDOWS-1252 |

## Quickstart

```bash
uv pip install --prerelease=allow pyahotts_iparrahotsa
```

```python
from pyahotts_iparrahotsa import AhoTTS

tts = AhoTTS()
print(tts.get_phonemes("Hau eta hori hemen daude.", ipa=True))
```

```text
[['h', "'a", 'w'], ['e', 't', 'a'], ['h', "'o", 'ɾ', 'i'], ['h', 'e', 'm', "'e", 'n'], ['d', 'a', 'w', 'ð', "'e"]]
```

## Pages

| Page | What you get there |
| :--- | :--- |
| [Usage](usage.md) | The class, installation and limits |
| [Phonemes](phonemes.md) | The phoneme output and the Northern phones |
| [Architecture](architecture.md) | The binding and the C engine |
| [Building](building.md) | How to build `libhtts` |
| [Versions](versions.md) | Which engine this package holds |
| [Testing](testing.md) | The tests and the golden fixtures |
| [Licensing](licensing.md) | The licences and the credits |
