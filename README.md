# XashXT-FWGS

A modernization workspace for the XashXT engine, using Xash3D FWGS as the compatibility and renderer reference.

## Target platforms

- Windows
- Android

## Modernization goals

- Establish a clean, buildable baseline before integrating changes.
- Preserve compatibility with existing Xash3D/XashXT game content and APIs.
- Improve renderer and GLSL shader paths with capability-aware fallbacks.
- Keep platform-specific build and runtime changes isolated where practical.

## Development approach

Changes should be integrated incrementally and validated on Windows and Android. Renderer features must retain a fallback path for devices or drivers that do not support the required graphics capabilities.

## Status

Repository initialization and baseline import are pending. No engine source has been imported yet.
