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
- Upstream maintenance branch: `fix/studio-core-texture-state`
- Pinned commit: `75bc68440032326944c19d3681a3aafddd8715ea`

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

The upstream Android Gradle configuration currently declares `armeabi-v7a`, `arm64-v8a` and `x86` ABI filters. Android CI checks that all three declared ABIs are present in the generated APK. The Studio Core Profile draw path mirrors the material's active diffuse-texture binding to texture unit 0 for sampling, restores the previous unit-0 binding and active texture unit, and caches/validates required shader uniform locations at initialization. The Studio mesh submission path checks submodel limits, vertex/index capacities, triangle counts and per-mesh index ranges before drawing. The Studio material system currently loads and samples normal, PBR, roughness, specular and gloss images on the CPU; bump-normal lighting and material reflection terms are folded into the per-vertex color array shared by the legacy and Core submission paths. The Core shader currently samples only the diffuse texture and forwards those CPU-computed vertex colors; it does not yet implement independent per-fragment PBR/normal-map sampling. Masked Studio materials use a GLSL fragment discard at the legacy alpha threshold (0.5), while compatibility contexts retain fixed-function alpha testing. Core Profile also forces the indexed VBO/EBO submission path even when the legacy `r_studio_drawelements` option is disabled, avoiding an illegal immediate-mode fallback. Lambert, ambient and dynamic-light calculations remain CPU-side to avoid double-lighting. This is a source-level integration; successful platform builds do not validate rendering on a real Core Profile GPU.

## Continuous integration

- `.github/workflows/android-ci.yml`: builds the Android APK and verifies ARM32, ARM64 and x86 libraries.
- `.github/workflows/windows-ci.yml`: builds Windows x86 and x64 with MSVC/Waf.
- `.github/workflows/c-cpp.yml`: configures and builds the Linux x64 engine with Waf.

Each workflow checks out this repository and the pinned upstream submodules. Build commands run inside `upstream/xash3d-fwgs`; generated artifacts are uploaded by GitHub Actions. Per-branch concurrency keeps an in-progress platform build running instead of cancelling it when a newer commit is pushed.

## Modernization roadmap

1. Establish reproducible upstream builds on Windows, Android and Linux.
2. Audit the FWGS renderer and public interfaces before porting legacy XashXT code.
3. Add renderer improvements behind capability checks and compatible fallbacks.
4. Keep each feature isolated in a reviewable commit and run platform CI.

### Planned renderer features

- GLSL shader modernization and robust shader capability detection.
- Validation of Core Profile parity for Studio Lambert, ambient and dynamic lighting (the existing CPU lighting path already supplies the vertex colors).
- Optional gloss/specular maps using the `*_gloss.tga` material convention.
- Improved water surface relief and shading.
- Experimental advanced rendering paths only when supported, with a fallback renderer for older OpenGL/GLES devices.

## Current status

- [x] Create the XashXT-FWGS project repository.
- [x] Pin the maintained FWGS fork as a Git submodule.
- [x] Update Android, Windows and Linux CI to build from the pinned source tree.
- [x] Run and validate the first complete platform builds.
- [x] Add an opt-in Studio GLSL draw-submission toggle on supported compatibility-profile contexts; retain the legacy renderer by default.
- [x] Add an initial Core Profile Studio shader, matrix uniforms, streamed VBO/EBO submission, diffuse-texture binding preservation, cached required uniform locations, Studio mesh buffer-capacity guards, and per-mesh index-range validation.
- [x] Move masked-material alpha testing into the GLSL 330 fragment shader and avoid removed fixed-function alpha-test/texture-environment/shading-model calls in the Core path.
- [ ] Complete Core Profile Studio state/lifecycle validation:
  - [ ] Verify VAO-owned element-buffer and attribute state across renderer passes.
  - [ ] Verify shader, buffer and VAO creation/deletion with a current context, including context recreation/loss.
  - [ ] Verify program, active texture, texture bindings, VAO, array-buffer and vertex-attribute restoration.
- [ ] Verify Core Profile parity for diffuse, chrome, alpha-test, additive, fullbright, remap and translucent render modes against the shared CPU material/color path.
- [ ] Compare normal-map bump lighting and PBR/roughness/specular/gloss reflection output on representative Studio models; decide whether per-fragment material sampling is needed or CPU vertex-color parity is sufficient.
- [ ] Verify Lambert, ambient-floor and dynamic entity-light parity against the legacy CPU lighting path; preserve vertex-color lighting without double-lighting.
- [ ] Add/run GPU-backed Core Profile smoke and image-comparison tests on real desktop drivers; compile-only CI is not a substitute.
- [ ] Port selected XashXT features only after Windows x86/x64, Android ABIs and Linux baseline CI are all green.

### Verified status (2026-12-19)

- Windows i386 and amd64 CI: passed on `90f9079cc53b41a60928fcf767799b129ebedf08`.
- Linux Waf CI: passed on the same commit.
- Android APK CI: passed, including `armeabi-v7a`, `arm64-v8a` and `x86` APK ABI checks.
- Runtime rendering on physical GPUs and matrix/lighting parity are not yet verified.

## Build-system note

The upstream engine uses Waf. Do not assume a root Makefile exists; use the upstream `waf` / `waf.bat` entry points and follow the upstream dependency setup scripts.
