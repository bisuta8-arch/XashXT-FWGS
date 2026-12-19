# XashXT-FWGS

A cross-platform XashXT modernization workspace based on the current Xash3D FWGS engine. The upstream engine is kept as a pinned Git submodule; XashXT-specific renderer and engine changes will be developed as isolated patches on top of that baseline.

## Source layout

The repository keeps project automation and documentation at its root. The complete upstream engine source is checked out here:

```text
XashXT-FWGS/
├── .github/workflows/       # Project CI workflows
├── .gitmodules              # Upstream source declaration
├── upstream/
│   └── xash3d-fwgs/         # Pinned FWGS engine source + its submodules
└── README.md
```

## Upstream baseline

- Repository: https://github.com/bisuta8-arch/xash3d-fwgs
- Branch: `feature/xashxt-fwgs-studio-glsl`
- Pinned commit: `0f7eaebd6e602c218b7d384a46a000bb1505f10a`

The upstream source is connected at `upstream/xash3d-fwgs` as a Git submodule. This preserves the upstream repository history and its own submodule graph rather than copying a ZIP archive. GitHub Actions checks out the pinned source recursively before building.

### Clone the complete source

```bash
git clone https://github.com/bisuta8-arch/XashXT-FWGS.git
cd XashXT-FWGS
git submodule update --init --recursive
```

If the repository was cloned with `--recurse-submodules`, the extra update command is not necessary.

## Target platforms

- Windows x86 (i386, 32-bit) and x64 (amd64, 64-bit).
- Android ARM32 (`armeabi-v7a`), ARM64 (`arm64-v8a`) and x86 (32-bit).
- Linux x86/x64 through the upstream Waf build system; the current Linux CI job is x64.

The upstream Android Gradle configuration currently declares `armeabi-v7a`, `arm64-v8a` and `x86` ABI filters. Android CI additionally checks that the two 32-bit ABIs are present in the generated APK.

## Continuous integration

- `.github/workflows/android-ci.yml`: builds the Android APK and verifies 32-bit ARM and x86 libraries.
- `.github/workflows/windows-ci.yml`: builds Windows x86 and x64 with MSVC/Waf.
- `.github/workflows/c-cpp.yml`: configures and builds the Linux x64 engine with Waf.

Each workflow checks out this repository and the pinned upstream submodules. Build commands run inside `upstream/xash3d-fwgs`; generated artifacts are uploaded by GitHub Actions.

## Modernization roadmap

1. Establish reproducible upstream builds on Windows, Android and Linux.
2. Audit the FWGS renderer and public interfaces before porting legacy XashXT code.
3. Add renderer improvements behind capability checks and compatible fallbacks.
4. Keep each feature isolated in a reviewable commit and run platform CI.

### Planned renderer features

- GLSL shader modernization and robust shader capability detection.
- Studio model Lambert lighting, dynamic lights and environment lighting.
- Optional gloss/specular maps using the `*_gloss.tga` material convention.
- Improved water surface relief and shading.
- Experimental advanced rendering paths only when supported, with a fallback renderer for older OpenGL/GLES devices.

## Current status

- [x] Create the XashXT-FWGS project repository.
- [x] Pin the maintained FWGS fork as a Git submodule.
- [x] Update Android, Windows and Linux CI to build from the pinned source tree.
- [ ] Run and validate the first complete platform builds.
- [x] Add an opt-in Studio GLSL draw-submission toggle on supported compatibility-profile contexts; retain the legacy renderer by default.
- [ ] Complete core-profile Studio modern-API shader loading, matrix/material uniforms, VBO/EBO submission, and full VAO/attribute-state restoration; validate the GLSL path on real GPUs.
- [ ] Port selected XashXT features after the baseline builds are clean.

## Build-system note

The upstream engine uses Waf. Do not assume a root Makefile exists; use the upstream `waf` / `waf.bat` entry points and follow the upstream dependency setup scripts.
