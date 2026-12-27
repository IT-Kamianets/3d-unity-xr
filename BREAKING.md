# Breaking changes

What games must change when they move to a new version of this package. Newest first. While the package is
`0.x`, a breaking change is a `minor` bump; list it here in the same pull request.

## 0.2.0

Needs Unity 6000.7 or newer. Upgrade the project first, or stay on the previous tag. No API was removed.

## 0.1.0

First release; nothing to migrate. If you used a build from before it: `XRPrimaryButtonAction` reads an
`EngineInput` action (default `Player/Jump`) instead of the XR device, and its serialized `controllerNode` field
is replaced by `action`.
