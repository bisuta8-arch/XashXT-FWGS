# XashXT-FWGS

A fresh XashXT modernization project built on the current Xash3D FWGS engine, with selected XashXT features to be ported as compatible, independently reviewed changes.

## Upstream baseline

- Repository: https://github.com/FWGS/xash3d-fwgs
- Upstream branch: `master`
- Upstream commit observed during project setup: `8bf7e770d8ca5d78392c5f7543dfbbd4a390ad3c`

This commit is a recorded starting reference, not yet imported into this repository. Re-check the upstream branch before importing so the baseline is current at integration time.

## Target platforms

- Windows x86 (i386, 32-bit) and x64 (amd64, 64-bit)
- Android ARM32 (`armeabi-v7a`) and x86 (32-bit), plus ARM64 (`arm64-v8a`); final APK ABI packaging is determined by the imported Gradle/native build configuration

## Continuous integration

GitHub Actions workflows are provided for:

- Android APK build (`.github/workflows/android-ci.yml`), with an explicit check that 32-bit ARM and x86 libraries are packaged.
- Native Linux C/C++ build (`.github/workflows/c-cpp.yml`).
- Windows x86 (i386, 32-bit) and x64 (amd64, 64-bit) MSVC builds (`.github/workflows/windows-ci.yml`).

The upstream FWGS engine uses Waf as its native build system; a generic Make-based build is not enabled because the upstream source does not provide a root Makefile. The workflows require the FWGS source tree and its build scripts to be imported before compilation can pass.

## Modernization principles

- Start from the current FWGS architecture rather than copying the legacy XashXT engine wholesale.
- Port XashXT-specific features selectively after checking API and renderer compatibility.
- Preserve existing GoldSrc/Xash3D game and mod compatibility.
- Keep renderer features capability-aware, with fallbacks for OpenGL, GLES and older devices.
- Validate Windows and Android builds independently.

## Planned renderer work

- GLSL shader modernization and robust shader capability detection.
- Studio model lighting: Lambert, dynamic lights and environment lighting.
- Optional gloss/specular maps using the `*_gloss.tga` material convention.
- Improved water surface relief and shading.
- Experimental advanced rendering paths only behind explicit capability checks and fallback modes.

## Status

- [x] Create the project repository.
- [x] Record the FWGS upstream baseline reference.
- [ ] Import the FWGS source tree and required submodules with Git history.
- [ ] Establish clean Windows x86/x64 and Android builds.
- [ ] Port selected XashXT features in isolated commits.
