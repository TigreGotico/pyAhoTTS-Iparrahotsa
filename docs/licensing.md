# Licensing and credits

<!-- agent-hint
covers: the licences of the package, the engine and the data
source: LICENSE, setup.py, COPYRIGHT_and_LICENSE_code.txt, COPYRIGHT_and_LICENSE_voices.txt
generated: no
verify: python -c "import re; R=re.findall(r'(?m)^.*\| \x60([\w.]+)\x60 \| \x60(.+)\x60 .$',open('docs/licensing.md').read()); assert len(R)==5 and all(q in open(f,encoding='latin-1').read() for f,q in R)"
see: index.md
-->

This package is a Python wrapper over a C++ engine, a voice and a dictionary. The parts have different terms, and this page quotes the file that states each one.

| Part | Terms | File | Text in the file |
| :--- | :--- | :--- | :--- |
| AhoTTS_Iparrahotsa engine (`src/`, compiled to `libhtts`) and the AhoCoder vocoder | GPL-3.0+ | `COPYRIGHT_and_LICENSE_code.txt` | `GPL-3.0+` |
| `hts_engine`, a part of the engine | modified BSD | `COPYRIGHT_and_LICENSE_code.txt` | `Modified BSD (Compatible with GNU GPL)` |
| Voice and linguistic data (`data_tts/`) | CC BY-SA 3.0 | `COPYRIGHT_and_LICENSE_voices.txt` | `Creative Commons Attribution-ShareAlike 3.0 Unported License` |
| Package metadata | GPL-3.0+ | `setup.py` | `GNU General Public License v3 or later (GPLv3+)` |
| Repository | GPL version 3 | `LICENSE` | `Version 3, 29 June 2007` |

MIT is meant for the Python wrapper (`pyahotts_iparrahotsa/__init__.py` and the packaging): you may reuse that code under MIT. No licence file states these terms. The compiled package links the GPL-3.0+ engine and ships the CC BY-SA 3.0 data, and `LICENSE` and `setup.py` name only the GPL, so the GPL-3.0+ governs its redistribution.

## Credits

AhoTTS and AhoTTS_Iparrahotsa are the work of the Aholab Signal Processing Laboratory, University of the Basque Country (UPV/EHU): the linguistic processing and the AhoCoder vocoder. `hts_engine` comes from the Nagoya Institute of Technology and the Tokyo Institute of Technology. The binding and the transcription patch follow [pyAhoTTS](https://github.com/TigreGotico/pyAhoTTS), which builds on the [ekaitz-zarraga/AhoTTS](https://github.com/ekaitz-zarraga/AhoTTS) fork.

---
[← Testing](testing.md) · [Home](index.md)
