# Electron 45.7.0 for macOS 12 Monterey

Intel x86_64 build with minimum macOS 12.0. Includes Chromium 156.0.8078.129 and Node.js 24.23.0. Built in Official Release mode with PGO and optimized ThinLTO.

Metal is used when available. On a Mac without a Metal device, the runtime selects ANGLE OpenGL automatically unless explicit graphics switches are supplied. OpenGL and WebGL capabilities depend on the GPU and driver.

- Archive: `electron-v45.7.0-macos12-darwin-x64.zip` (125,265,300 bytes)
- SHA-256: `fdcce45c88209bba6fa340bfcaacb38b917da4298f966aa62c9993d977437f03`
- [Build recipe, pinned revisions and patches](https://github.com/legacy-macos12-builds/electron/tree/main/recipes/electron-45.7.0)
- [Stay on Monterey](https://stayonmonterey.fyi/)

## Validation

The exact ZIP passed its SHA-256 and archive integrity checks. The executable and framework report minimum macOS 12.0. Node-mode startup and the GUI GPU smoke test passed on macOS 12.7.6 with a Radeon RX 6800 XT. Default ANGLE Metal and explicit `--use-angle=gl` both enabled hardware compositing and rasterization and returned the expected WebGL pixel with no GL error. Automatic OpenGL selection on non-Metal hardware was outside this release's test coverage.
