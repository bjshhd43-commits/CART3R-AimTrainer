# CART3R Aim Tracking Simulator (Unity 3D / Android)

Project source scaffold for a standalone aim-tracking practice simulator. It does not read, modify, inject into, or interact with Free Fire or any other game.

## Requirements
- Unity 2022.3 LTS or newer
- Android Build Support (SDK, NDK, OpenJDK) installed via Unity Hub
- Input: Unity's built-in legacy touch API (`Input.touchCount`), no extra package required

## Create the Unity project
1. Unity Hub → New project → **3D Core** (Built-in Render Pipeline).
2. Name it `CART3R_AimTracking`.
3. Copy the `Assets` folder from this package into the project.
4. Open `Assets/Scenes/TrainingScene` if you create the scene using the steps below. The scripts are designed to create a playable scene automatically when `AimTrainerBootstrap` is added to an empty GameObject.

## Fast scene setup (recommended)
1. Create a new scene and save it as `Assets/Scenes/TrainingScene.unity`.
2. Create an empty GameObject named `CART3R_Bootstrap`.
3. Add component `AimTrainerBootstrap`.
4. Press Play. The bootstrap creates a lit practice arena, target, camera, touch input, and runtime UI.
5. For Android, use File → Build Settings → Android → Switch Platform, add `TrainingScene` to Scenes In Build, then Build.

## Android Player Settings
- Player Settings → Resolution and Presentation → Default Orientation: Landscape Left (or Auto Rotation with portrait disabled).
- Other Settings → Scripting Backend: IL2CPP recommended.
- Target Architectures: ARM64 enabled. ARMv7 optional.
- Minimum API Level: Android 6.0 (API 23) or your device's supported minimum.
- Active Input Handling: Both (or Input Manager). This project uses `UnityEngine.Input`.
- Set a unique Package Name, e.g. `com.carter.aimtracking`.

## Controls
- Touch and drag anywhere in the arena to rotate the camera / aim.
- Keep the reticle on the moving target to accumulate tracking time.
- Targets periodically respawn at a new position.
- On desktop, hold left mouse and drag to test in the Editor.

## Scripts
- `AimTrainerBootstrap.cs`: creates the runtime arena and wires components.
- `AimCameraController.cs`: touch/mouse look and reticle ray.
- `TrackingTarget.cs`: target movement and respawn.
- `TrackingSession.cs`: scoring, tracking percentage, hit-time and session duration.
- `AimTrainerUI.cs`: runtime HUD and buttons.

## Notes
This is a training sandbox. The tracking score measures how often the reticle stays near the target; it is not an in-game aim assist and does not provide an advantage in third-party games.
