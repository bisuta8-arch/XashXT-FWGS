# XashXT Renderer Modernization Roadmap

This roadmap describes the intended order of renderer work on top of the pinned FWGS engine. It is a plan, not a claim that these features are already implemented.

## Stage 1 — Baseline and capability detection

- Build the unmodified engine on Windows x86/x64 and Android.
- Record available OpenGL, OpenGL ES, shader-language and texture-format capabilities.
- Centralize feature checks; do not infer support from platform names alone.
- Keep the existing fixed-function and GLES paths operational.

## Stage 2 — Studio model lighting

- Audit the existing studio renderer and its light accumulation.
- Restore or extend Lambert diffuse lighting.
- Add dynamic studio lights with bounded per-model work.
- Add environment lighting as an optional contribution.
- Preserve a predictable fallback when shader support is unavailable.

Target controls to review: `r_studio_lambert`, `r_studio_elights`, `r_studio_lighting_environment`.

## Stage 3 — Gloss/specular materials

- Add opt-in gloss-map lookup using `materials/<model>/<texture>_gloss.tga`.
- Define a documented channel/intensity convention before implementing sampling.
- Use a conservative default so existing materials do not become unexpectedly shiny.
- Add texture caching and missing-map fallback behavior.
- Expose the feature through `gl_specular` only after the material path is validated.

## Stage 4 — Water surface relief

- Audit current water surfaces and their texture-coordinate animation.
- Add a low-cost normal/height-based relief path where supported.
- Preserve depth, transparency and sorting behavior.
- Scale shader quality by available texture units and shader capabilities.
- Keep a visually acceptable legacy water fallback.

## Stage 5 — Advanced rendering experiments

- Evaluate screen-space or hybrid ray-tracing experiments only on capable desktop APIs.
- Keep the feature disabled by default until validated.
- Provide deterministic fallback paths for Windows, Linux and Android devices without the required APIs.
- Do not make ray tracing a requirement for engine startup or basic gameplay.

## Validation matrix

| Platform | Required architecture coverage |
|---|---|
| Windows | x86 and x64 |
| Android | armeabi-v7a, arm64-v8a and x86 |
| Linux | x86/x64; CI currently targets x64 |

For each renderer change, test startup, map loading, studio models, transparent surfaces, texture fallback, and switching between available renderers.
