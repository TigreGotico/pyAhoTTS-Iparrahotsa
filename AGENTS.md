# AGENTS.md

`pyahotts_iparrahotsa` is a `ctypes` binding for `libhtts` from AhoTTS_Iparrahotsa, the Northern Basque engine.

## Map

- `pyahotts_iparrahotsa/__init__.py`: the `AhoTTSIparrahotsa` class and `SAMPA_TO_IPA`.
- `pyahotts_iparrahotsa/libhtts_x86_64.so`: the compiled engine. `data_tts/` holds the voice and the dictionary.
- `src/`: the C and C++ engine. `src/htts_wrapper.cpp` is the C API of the binding.
- `test/`: tests and golden fixtures.
- `docs/`: start at `docs/index.md`.

## Commands

```bash
uv venv
uv pip install --prerelease=allow -e '.[test]'
.venv/bin/pytest -q test
```

## Rules

- `test/fixtures/iparrahotsa_golden_eu.json` is the recorded output of the engine. Regenerate it only when the engine changes, and review the diff.
- A change in `src/` needs a new build of the committed `.so`.
- `pyahotts_iparrahotsa/version.py` belongs to the release workflow. Do not edit it.
- Open pull requests against `dev`.
