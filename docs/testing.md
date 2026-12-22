# Test the binding

<!-- agent-hint
covers: what the tests check and how to make the golden fixtures again
source: test/test_e2e.py, test/test_phonemes.py
generated: no
verify: grep -q 'def test_phonemes_match_golden' test/test_e2e.py && test -f test/fixtures/iparrahotsa_golden_eu.json
see: licensing.md
-->

The tests keep the output of the compiled library equal to the recorded output of the engine.

```bash
uv pip install --prerelease=allow -e '.[test]'
pytest -q test
```

- `test/test_phonemes.py` checks the shape of `get_phonemes`, the SAMPA to IPA map, stress marks, empty input, the Northern features and synthesis after a transcription.
- `test/test_e2e.py` checks that `get_phonemes` reproduces `test/fixtures/iparrahotsa_golden_eu.json`, that `get_tts` gives at least the recorded number of bytes, and that `h` is a phone.

## Golden fixtures

Make the fixtures again only when the engine changes, and review the diff. This script keeps the recorded sentences and sizes, and writes the transcriptions again:

```python
import json
from pyahotts_iparrahotsa import AhoTTS

path = "test/fixtures/iparrahotsa_golden_eu.json"
golden = json.load(open(path, encoding="utf-8"))
tts = AhoTTS()
golden["phonemes"] = {s: tts.get_phonemes(s, ipa=True) for s in golden["phonemes"]}
json.dump(golden, open(path, "w", encoding="utf-8"), ensure_ascii=False, indent=1)
```

Pull requests run the shared workflows of `OpenVoiceOS/gh-automations`.

---
[← Versions](versions.md) · [Home](index.md) · [Licensing →](licensing.md)
