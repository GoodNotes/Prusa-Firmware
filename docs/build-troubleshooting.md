# Build Troubleshooting (macOS, Ink Robot fork)

This note documents build issues encountered while producing a flashable firmware from:

- Branch: `prototype/auto-z-probing`
- Commit: `767df243`
- Target: `MK3_ENGLISH`

## 1) Bootstrap download failed (network blocked)

### Symptom
`utils/build.py` failed during `utils/bootstrap.py` with URL/network errors while downloading pinned dependencies.

### Cause
Build requires downloading toolchain/dependencies into `.dependencies` on first run.

### Fix
Allow network access for the build/bootstrap step, then rerun.

---

## 2) Python package install blocked by PEP 668

### Symptom
`bootstrap.py` failed while installing Python packages (`pyelftools`, `polib`, `regex`) with:
`externally-managed-environment`.

### Cause
System/Homebrew Python prevents global `pip install` in managed environments.

### Fix
Use a local virtual environment:

```bash
python3 -m venv .venv
.venv/bin/python utils/build.py ...
```

---

## 3) Missing `lang/po/Firmware_en.po` when building default target

### Symptom
Ninja error:
`... needed by ... MK3_en.bin, missing and no known rule to make it`

### Cause
The default build path from `utils/build.py` goes through `ALL`, which triggers multilingual language artifact generation that expected `lang/po/Firmware_en.po` in this tree.

### Fix
Build only the firmware target directly:

```bash
.dependencies/cmake-3.22.5/bin/cmake -S . -B build/mk3_release -G Ninja \
  -DCMAKE_BUILD_TYPE=Release -DCMAKE_TOOLCHAIN_FILE=cmake/AvrGcc.cmake \
  -DFW_VARIANTS=MK3

.dependencies/cmake-3.22.5/bin/cmake --build build/mk3_release --target MK3_ENGLISH
```

---

## 4) AVR compile error in `M890` (`goto cleanup`)

### Symptom
`Marlin_main.cpp` failed with errors like:
`jump to label 'cleanup' crosses initialization of ...`

### Cause
`gcode_M890()` uses `goto cleanup;` from multiple failure paths. AVR GCC rejects jumps that cross initialization of later local variables.

### Fix
Hoist/localize variable declarations before possible `goto cleanup` paths and assign values later.

Edited file:

- `Firmware/Marlin_main.cpp` (`gcode_M890` local variable layout)

---

## Successful output

Flashable artifact produced:

- `build/mk3_release/MK3_FW_3.14.1_ENGLISH.hex`
- SHA-256: `0239ceb9fb9cf1d2a601893f8df70690c86106b0a7041612e482cde57bf6bf66`
