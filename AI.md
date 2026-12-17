# AI.md: 3d-unity-xr (for coding agents)

`com.itkamianets.3d-unity-xr` is the VR layer of the IT-Kamianets 3D Engine: a rig that puts a headset camera and
two controller hands on a character, comfort options (snap and smooth turn, vignette), a headset status and a few
VR helpers for menus. Vendor-neutral: no Meta SDK and no XR plug-in inside; the game picks the runtime (OpenXR),
and the rig reads the headset and controllers through `3d-unity-input` (`EngineInput.Default`). Namespace
`ITKamianets.Engine.XR`, assembly `ITKamianets.Engine.XR` (Runtime), `ITKamianets.Engine.XR.Editor` (Editor, no
code yet). Unity 6000.6. Version in `package.json`.

Depends on `3d-unity-core`, `3d-unity-input`, `3d-unity-character`, the Input System, `uGUI` and the XR module.
`HandSide` comes from `3d-unity-input`. The VR walking and turning logic is not here: it is in
`3d-constructor-vr-controls` (`VRControls`), which reads this rig.

## Public API by file

| File | Public API |
| --- | --- |
| `Runtime/XRCharacterRig.cs` | `XRCharacterRig` (MonoBehaviour, `DefaultExecutionOrder(-50)`, serialized `target` (`CharacterMotor`) and `RigSettings`): `Origin`, `Camera`, `Head`, `HeadOffset`, `HeadHeight`, `HeadYaw`, `IsTracking`, `BodyFollowsHead` (set by the controls), `Motion` (set by the controls, drives the vignette), `Settings`, `Target`, `Hand(HandSide)`, `IsHandTracked(HandSide)`, `TryGetHandRay(HandSide, out Ray)`, `Recenter()`, event `Turned(float)`. `RigSettings` fields: `Leash`, `TeleportDistance`, `Smoothing`, `HideBody`, `ShowHandMarkers`, `NearClip`, `FarClip`. |
| `Runtime/XRComfort.cs` | `XRComfort`: `SnapTurn`, `SnapAngle`, `SmoothTurnSpeed`, `Vignette`, `VignetteStrength`; static `Current`, `Load()`, event `Changed`; `Save()` writes to `EngineStorage` (key `xr.comfort`). |
| `Runtime/ComfortVignette.cs` | `ComfortVignette`: `Strength` (0 open, 1 closed), static `Create(Camera)`. A uGUI image on a camera-space canvas. |
| `Runtime/XRModeSwitch.cs` | `XRModeSwitch`: serialized `vrOnly[]` and `flatOnly[]` behaviours; `IsVR`. Enables one set by `XRStatus.IsActive`, both off when disabled. |
| `Runtime/XRHeadDriver.cs` | `XRHeadDriver` (needs a `Camera`, order 50, serialized `pointerLength`): a scene camera without a rig follows the headset and shows two pointer rays. No effect on flat screens. |
| `Runtime/XRVisuals.cs` | static `XRVisuals`: `Marker(Transform, size)`, `Pointer(Transform, length)`, `SetUITrackingOrigin(Transform, onlyIfCurrent = null)` (sets `xrTrackingOrigin` of the scene's `InputSystemUIInputModule`). |
| `Runtime/XRPrimaryButtonAction.cs` | `XRPrimaryButtonAction`: `UnityEvent OnPressed`, `Action` (an `EngineInput` action path, default `Player/Jump`). Fires once per press. |
| `Runtime/StatusHud.cs` | `StatusHud` (needs a `TMP_Text`): `Status`, `FollowView`, `SetStatus(string)`, `SnapToView()`. |
| `Runtime/XRStatus.cs` | static `XRStatus`: `IsActive` (headset running or a simulated one connected), `IsHeadsetActive`, `DeviceName`, `HeadsetModel`. |
| `Runtime/ITKamianets.Engine.XR.asmdef` | Runtime assembly (references Core, Input, Character, Input System, TextMeshPro, uGUI). |
| `Editor/`, `Tests/Runtime`, `Tests/Editor` | Editor assembly and NUnit test assemblies. No code or test cases yet. |

## Usage rules

- Put `XRCharacterRig` on the local player only (an owner-only component in a networked game). It creates the XR
  origin at the scene root, switches off the scene's previous main camera and makes its own camera the main one.
- The rig follows the character; the character never follows the rig directly. The controls read `HeadOffset` and
  `HeadYaw` and walk the body, so walls still block. Do not move the origin or the character from outside.
- Pick the VR or flat set of components with `XRModeSwitch` (keep the listed components disabled in the prefab),
  or branch on `XRStatus.IsActive`. Do not test for a device in game code.
- Read buttons through `EngineInput` actions (`XRPrimaryButtonAction`), never from the XR device, so the same
  code answers to Space or a gamepad on PC.
- Comfort settings belong to the player: change `XRComfort.Current` and call `Save()`. Do not hard-code turning.
- Put no Meta, Oculus or vendor SDK code here. Platform specifics belong to the game.

## Traps

- `XRStatus.IsActive` is also true with a simulated headset (the XR Interaction Toolkit's Device Simulator), so
  the editor can run the VR path. `IsHeadsetActive` is the real device only.
- Only one component may own the main camera. `XRHeadDriver` is for a scene camera without a rig (behind a menu);
  do not run it next to an `XRCharacterRig` that owns the main camera. `XRModeSwitch` turns the old owner off first.
- `XRModeSwitch.OnDisable` turns both sets off. On a networked player, enable it on the owner only.
- `Recenter()` needs a headset pose (`EngineInput.Default.TryReadHead`); it does nothing before tracking starts.
- The view is smoothed by `RigSettings.Smoothing` (default 25 ms) to hide a 60 Hz network tick on a 72-120 Hz headset.
- `HeadOffset` is on the ground plane only; a head the body cannot reach is held at `Leash` (0.3 m).
- `ComfortVignette` is a uGUI canvas on the camera: it needs the `UnityEngine.UI` module.
- Every visible file or folder in this package needs its `.meta` with a unique guid, committed. Create C# files
  in Unity (it writes the `.meta`), or copy the guid format by hand and check with
  `node .release/check-package.mjs`. Never rename a file without its `.meta`: references use the guid.

## Verification honesty

CI does not run Unity (no license): C# is not compiled and `Tests/` do not run there. CI checks the changeset,
`package.json`, the `.meta` pairs and the release step. Compile and run the Test Runner (EditMode and PlayMode)
in Unity 6000.6 before opening a pull request, and say so in it. VR behaviour (tracking, turning, crouching) needs
a headset or the Device Simulator; say which one you used.

## Releasing

Not by hand. Add `.changeset/<topic>.md`; the owner merges; the "chore(release): publish" pull request bumps
`package.json` and writes `CHANGELOG.md`; merging it creates the tag `v<version>` and a GitHub release.
See `AGENTS.md` and `CONTRIBUTING.md`.
