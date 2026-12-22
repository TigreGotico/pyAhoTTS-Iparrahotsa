# Licensing and credits

<!-- agent-hint
covers: the licences of the package, the engine and the data
source: LICENSE, setup.py, COPYRIGHT_and_LICENSE_code.txt, COPYRIGHT_and_LICENSE_voices.txt
generated: no
verify: grep -q 'GPLv3+' setup.py && grep -q 'Version 3, 29 June 2007' LICENSE
see: index.md
-->

The engine and the data have different terms. This page lists them.

| Part | Terms | Where they are stated |
| :--- | :--- | :--- |
| Repository and package metadata | GPL version 3 (`setup.py`: GPL-3.0+) | `LICENSE`, `setup.py` |
| AhoTTS_Iparrahotsa engine (`src/`, `libhtts`) | GPL-3.0+, with a modified BSD part (`hts_engine`) | `COPYRIGHT_and_LICENSE_code.txt` |
| Voice and linguistic data (`data_tts/`) | Creative Commons Attribution-ShareAlike 3.0 Unported | `COPYRIGHT_and_LICENSE_voices.txt` |

## Credits

AhoTTS and AhoTTS_Iparrahotsa are the work of the Aholab Signal Processing Laboratory, University of the Basque Country (UPV/EHU): the linguistic processing and the AhoCoder vocoder. `hts_engine` comes from the Nagoya Institute of Technology and the Tokyo Institute of Technology. The binding and the transcription patch follow [pyAhoTTS](https://github.com/TigreGotico/pyAhoTTS), which builds on the [ekaitz-zarraga/AhoTTS](https://github.com/ekaitz-zarraga/AhoTTS) fork.

---
[← Testing](testing.md) · [Home](index.md)
