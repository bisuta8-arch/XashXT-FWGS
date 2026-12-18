# Contributing to XashXT-FWGS

## Get the complete source

Clone the project with its nested repositories:

```bash
git clone --recurse-submodules https://github.com/bisuta8-arch/XashXT-FWGS.git
cd XashXT-FWGS
```

If it is already cloned:

```bash
git submodule update --init --recursive
```

The engine source is located at `upstream/xash3d-fwgs`. It is a separate Git repository and is pinned by the parent project.

## Make an engine change

1. Enter the engine submodule.
2. Create a feature branch in the `bisuta8-arch/xash3d-fwgs` fork.
3. Make a focused change and test it on the relevant renderer/platform.
4. Commit and push the change to the fork.
5. Return to the root `XashXT-FWGS` repository.
6. Commit the updated submodule pointer together with any project-level documentation or CI changes.

Example:

```bash
cd upstream/xash3d-fwgs
git switch -c feature/my-renderer-change
# edit, build and test
git add .
git commit -m "ref: add my renderer change"
git push -u origin feature/my-renderer-change

cd ../..
git add upstream/xash3d-fwgs
git commit -m "Update engine submodule"
git push
```

Do not commit build output, SDK downloads, game data, or generated binaries.

## Compatibility requirements

- Preserve GoldSrc/Xash3D behavior unless a change is explicitly opt-in.
- Keep Windows x86/x64 and Android ARM32/ARM64/x86 in mind.
- Guard optional renderer paths with runtime capability checks.
- Provide a fallback for older OpenGL/GLES devices.
- Keep shader and renderer changes isolated so regressions can be bisected.
- Do not claim a platform is supported until its CI build and runtime behavior have been checked.

## Pull request checklist

- [ ] Explain the behavior change and affected renderer/platforms.
- [ ] Include the relevant build/test result.
- [ ] Check 32-bit compatibility where applicable.
- [ ] Check that default settings preserve existing behavior.
- [ ] Update documentation and the parent submodule pointer.
