# Changelog

All notable changes to this package are documented in this file. Since 0.1.0 the entries are written by
[Changesets](https://github.com/changesets/changesets) when the release pull request is merged; do not edit
the new sections by hand. The format follows [Keep a Changelog](https://keepachangelog.com/en/1.0.0/) and
the package adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## 0.2.0

### Minor Changes

- [#2](https://github.com/IT-Kamianets/3d-unity-xr/pull/2) [`5489660`](https://github.com/IT-Kamianets/3d-unity-xr/commit/54896608c1101941fcd61c36adbe5990bed4d8b3) Thanks [@DmytroHoncharUA](https://github.com/DmytroHoncharUA)! - Needs Unity 6000.7 or newer (was 6000.6). The API did not change.

## 0.1.0

### Added

- `XRCharacterRig` (headset camera and hands on a `CharacterMotor`, room-scale steps, eye height, snap/smooth turn, teleport re-facing, body hidden, view smoothing, UI tracking origin), `XRComfort`, `ComfortVignette`, `XRModeSwitch`, `XRHeadDriver`, `XRVisuals`, `XRStatus.IsActive`.
- Depends on `3d-unity-character` and the Input System.
- `StatusHud` (world-space status text; can follow the view), `XRStatus`.

### Changed

- `XRPrimaryButtonAction` reads an `EngineInput` action (default `Player/Jump`) instead of the XR device; its serialized `controllerNode` field is replaced by `action`.
