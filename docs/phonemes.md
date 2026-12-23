# Phoneme transcription

<!-- agent-hint
covers: the format of get_phonemes and the Northern phones
source: pyahotts_iparrahotsa/__init__.py, src/htts_wrapper.cpp
generated: no
verify: python -c "import re,sys,subprocess as s,textwrap as w; t=open(sys.argv[1]).read(); b=lambda k: ''.join(w.dedent(x) for x in re.findall(r'^ *\x60{3}'+k+r'\n(.*?)^ *\x60{3}',t,re.S|re.M)); f=lambda p: p.stdout+'FAILED'*bool(p.returncode); r=lambda *c: f(s.run(c,capture_output=True,text=True)); sys.exit(r(sys.executable,'-c',b('python'))!=b('text') or any(r('bash','-c',c).split()!=re.sub('(?m)^# ','',o).split() for c,o in re.findall(r'(?m)^(\w.*)\n((?:# .*\n)+)',b('bash'))))" docs/phonemes.md
see: architecture.md
-->

`get_phonemes()` runs the linguistic front end only, with the Northern rules (`PhTIparralde`), so you can use it as a grapheme-to-phoneme step.

## Example

```python
from pyahotts_iparrahotsa import AhoTTS

tts = AhoTTS()
print(tts.get_phonemes("Hau eta hori.", ipa=True))
```

```text
[['h', "'a", 'w'], ['e', 't', 'a'], ['h', "'o", 'ɾ', 'i']]
```

## Output format

- The result is a list of words. Each word is a list of phones in order.
- A leading `'` marks the stressed vowel.
- The phones are SAMPA, or IPA with `ipa=True`. Pauses are not in the output.

The engine normalizes the text, converts graphemes to phonemes, makes syllables, assigns stress and names each phone with its own SAMPA table.

## Northern phones

| SAMPA | IPA | Where it comes from |
| :--- | :--- | :--- |
| `h` | `h` | the letter `h`, also at the start of a word |
| `y` | `y` | the letter `ü` (there is no such phone for `ö`: `böré` gives `b o ʁ 'e`) |
| `R` | `ʁ` | a strong or final `r`, apart from the tap `r` |
| `a~` `e~` `o~` | `ã` `ẽ` `õ` | nasal vowels of some French names, such as `Olympique` |

## SAMPA to IPA

`ipa=True` maps each phone through `SAMPA_TO_IPA` and keeps the stress mark. Print the full table with this command:

```bash
python -c "from pyahotts_iparrahotsa import SAMPA_TO_IPA; print(SAMPA_TO_IPA)"
```

The base table matches the one of the [arrandi phonemizer](https://huggingface.co/spaces/arrandi/phonemizer-eus-esp). The [tests](testing.md) hold the output of this package.

---
[← Usage](usage.md) · [Home](index.md) · [Architecture →](architecture.md)
