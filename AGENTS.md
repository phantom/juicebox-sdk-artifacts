# Repository instructions

## Purpose
This repository stores reproducible prebuilt FFI and JNI artifacts for the Juicebox SDK. It is intended to be checked out as the Juicebox SDK repository's `artifacts/` submodule.

## Layout
- `ffi/`: static libraries for supported Apple targets.
- `jni/`: shared libraries for supported Android ABIs.
- `checksums.txt`: SHA-256 checksums generated for the committed artifacts.
- `build.sh`: entrypoint used from the parent Juicebox SDK checkout.
- `build_inner.sh` and `Dockerfile`: reproducible cross-compilation environment.

## Build and validation
From the parent Juicebox SDK checkout, run `./artifacts/build.sh` to build both FFI and JNI artifacts. Use `./artifacts/build.sh --ffi` or `./artifacts/build.sh --jni` to build one artifact set. The build regenerates `artifacts/checksums.txt`; compare that file and the built binaries before committing a tagged release update.

New artifacts should only be committed for published and tagged Juicebox SDK releases.
