# Build libhtts

<!-- agent-hint
covers: how to compile the engine library and where to put it
source: CMakeLists.txt, src/CMakeLists.txt, pyahotts_iparrahotsa/__init__.py
generated: no
verify: grep -q 'libhtts_{platform.machine()}.so' pyahotts_iparrahotsa/__init__.py && test -f pyahotts_iparrahotsa/libhtts_x86_64.so
see: architecture.md
-->

The repository holds a compiled library for `x86_64`. Build `libhtts` for another platform, such as `aarch64`, or after a change in `src/`.

## Steps

1. Configure and build. CMake 4 and later need the policy flag.

   ```bash
   mkdir build && cd build
   cmake .. -DCMAKE_POLICY_VERSION_MINIMUM=3.5
   make -j"$(nproc)"
   ```

2. The library is `build/src/libhtts.so`.
3. To put it in the package, copy it to the name of your machine:

   ```bash
   cp src/libhtts.so ../pyahotts_iparrahotsa/libhtts_$(uname -m).so
   ```

For a platform without a packaged library, pass the path:

```python
from pyahotts_iparrahotsa import AhoTTS

tts = AhoTTS(lib_path="/path/to/libhtts.so")
```

---
[← Architecture](architecture.md) · [Home](index.md) · [Versions →](versions.md)
