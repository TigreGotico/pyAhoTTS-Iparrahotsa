# Which engine this package holds

<!-- agent-hint
covers: which AhoTTS engine the package holds and when to use it
source: src/, test/fixtures/iparrahotsa_golden_eu.json
generated: no
verify: python -m pytest -q -p no:cacheprovider test/test_e2e.py::test_phonemes_match_golden
see: testing.md
-->

This page tells you whether this package or pyAhoTTS fits your task.

The package holds [AhoTTS_Iparrahotsa](https://github.com/aholab/AhoTTS_Iparrahotsa), a Northern Basque fork of the original AhoTTS engine. It differs from the Southern engine in its rules, its dictionary and its input encoding.

| Package | Engine | Languages |
| :--- | :--- | :--- |
| `pyahotts_iparrahotsa` | AhoTTS_Iparrahotsa | Northern Basque |
| [pyAhoTTS](https://github.com/TigreGotico/pyAhoTTS) | AhoTTS, as in [ekaitz-zarraga/AhoTTS](https://github.com/ekaitz-zarraga/AhoTTS) | Southern Basque, Spanish |

If your phonemes must match a voice model, use the engine that the model was trained with. Another dialect or release gives input that the model did not see.

---
[← Building](building.md) · [Home](index.md) · [Testing →](testing.md)
