# Synthesize speech and transcribe text

<!-- agent-hint
covers: how to install the package, how to call the class and what fails
source: pyahotts_iparrahotsa/__init__.py, setup.py
generated: no
verify: python -c "import re,sys,subprocess as s,textwrap as w; d=__import__('tempfile').TemporaryDirectory(); t=open(sys.argv[1]).read(); b=lambda k: ''.join(w.dedent(x) for x in re.findall(r'^ *\x60{3}'+k+r'\n(.*?)^ *\x60{3}',t,re.S|re.M)); f=lambda p: p.stdout+'FAILED'*bool(p.returncode); r=lambda *c: f(s.run(c,capture_output=True,text=True,cwd=d.name)); sys.exit(r(sys.executable,'-c',b('python'))!=b('text') or any(r('bash','-c',c).split()!=re.sub('(?m)^# ','',o).split() for c,o in re.findall(r'(?m)^(\w.*)\n((?:# .*\n)+)',b('bash'))))" docs/usage.md
see: phonemes.md
-->

All functions are on one class, `AhoTTSIparrahotsa`, which is also exported as `AhoTTS`.

## Example

```python
from pyahotts_iparrahotsa import AhoTTSIparrahotsa

tts = AhoTTSIparrahotsa()
tts.get_tts("Kaixo, ongi etorri!", wav_path="eu.wav")
print(tts.get_phonemes("Hau eta hori."))
print(tts.get_phonemes("bürü", ipa=True))
```

```text
[['h', "'a", 'w'], ['e', 't', 'a'], ['h', "'o", 'r', 'i']]
[['b', 'y', 'ʁ', 'y']]
```

## Install

```bash
uv pip install --prerelease=allow pyahotts_iparrahotsa
```

The one dependency is `numpy`. The wheel holds `libhtts` for Linux `x86_64`, the voice `aholab_eu_female` and the dictionary `eu_dicc.dic`. On another platform, such as `aarch64`, [build `libhtts`](building.md) and pass `lib_path`.

To install from source:

```bash
git clone https://github.com/TigreGotico/pyAhoTTS-Iparrahotsa
cd pyAhoTTS-Iparrahotsa
uv venv
uv pip install --prerelease=allow -e '.[test]'
```

## `AhoTTSIparrahotsa(lib_path=None, data_path=...)`

| Argument | Default | Effect |
| :--- | :--- | :--- |
| `lib_path` | the packaged `libhtts_<machine>.so` | the engine library. `<machine>` is `platform.machine()`. |
| `data_path` | the packaged `data_tts` | the directory with `dicts/` and `voices/` |

The first call creates the engine.

## `get_tts(text, lang="eu", wav_path=None)`

It returns raw 16-bit mono PCM at 16 kHz as `bytes`. With `wav_path`, it also writes a WAV file. It returns `b""` when the engine gives no samples.

```python
import numpy as np

samples = np.frombuffer(tts.get_tts("Kaixo!"), dtype=np.int16)
print(samples.dtype)
```

```text
int16
```

## `get_phonemes(text, lang="eu", ipa=False)`

It returns one list of phones for each word, and it makes no audio. A `'` before a phone marks stress. The engine expands numbers and abbreviations before the transcription. The function returns `[]` when the engine gives no result. See [Phonemes](phonemes.md).

The binding encodes the text as WINDOWS-1252. A character outside that set becomes `?`. The letter `ö` is in the set, but the engine reads it as `o`.

## Limits

- **Give `get_tts` one sentence in each call.** With two or more sentences, it returns the audio of the first sentence only. The rest stays in the engine, and a later call returns it instead of its own audio.
- **`get_phonemes` can leave text in the engine too.** This happens when no word comes before a sentence mark, an emoji or another character that the engine cannot read, as in `? bai`. The call returns `[]`, and the next call returns `bai` instead of its own text. Remove such characters from the start of the text.
- **`lang` must be `eu`.** Another value ends the Python process.

---
[Home](index.md) · [Phonemes →](phonemes.md)
