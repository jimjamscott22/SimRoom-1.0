# Development State

**Last updated:** December 29, 2026

## Current Phase

Phase 1: Foundation. Milestone reached: in Room 0 the player aims at a button, presses `E`, and the door opens.

## Completed December 29, 2026

- Upgraded to Unreal Engine 5.9 and enabled the Unreal MCP plugin.
- Renamed the project file to `SimRoom10.uproject` (Unreal would not open a project name containing a `.`).
- Created Blueprint children of the native classes: `BP_SimRoomGameMode`, `BP_SimRoomCharacter`, `BP_SimRoomPlayerController`, `BP_Door`, `BP_Button`.
- Created `WBP_HUD` (crosshair and interaction prompt), added to the viewport by `BP_SimRoomPlayerController`.
- Created `M_SimRoomSurface` and six material instances.
- Built `M_Room00_Tutorial` and set it as the editor startup map and game default map.

Verified in play-in-editor with simulated key input:

- `E` does nothing when no interactable is in view.
- The prompt appears when aiming at the button and disappears after it is used.
- The closed door blocks the player; pressing the button opens it and the player can walk through.
- Pressing `E` again after the one-shot button is used has no effect.
- Jump works.

## Completed May 14, 2026

- Read the project roadmap and specs:
  - `docs/implementation-plan.md`
  - `docs/spec-sheet.md`
  - `simroom_project_blueprint.md`
- Confirmed the repo was a clean Unreal project shell with docs, config, and content folders, but no generated `.uasset` Blueprints yet.
- Added a native Unreal C++ module named `SimRoom`.
- Added Blueprintable native Phase 1 foundations:
  - `ASimRoomGameMode`
  - `ASimRoomCharacter`
  - `ASimRoomPlayerController`
  - `ASimRoomHUD`
  - `USimRoomInteractionComponent`
  - `UInteractableInterface`
  - `UTriggerableInterface`
  - `ASimRoomDoor`
  - `ASimRoomButton`
- Updated `SimRoom1.0.uproject` to include the `SimRoom` runtime module.
- Updated `Config/DefaultEngine.ini` to use `/Script/SimRoom.SimRoomGameMode`.
- Updated `Config/DefaultInput.ini` with legacy input mappings:
  - WASD movement
  - Mouse look
  - Space jump
  - `E` interact
  - Escape pause
- Added `docs/phase-1-editor-setup.md` with the Room 0 Blueprint/editor assembly steps.
- Updated `README.md` to reflect native Phase 1 foundation progress.

## Build Verification (May 14, 2026, UE 5.7)

UnrealBuildTool was found through the installed Unreal Engine 5.7 path:

```text
C:\Program Files\Epic Games\UE_5.7\Engine\Build\BatchFiles\Build.bat
```

Visual Studio Community 2026 was configured with:

- Game development with C++
- MSVC Build Tools for x64/x86 (Latest)
- Windows 11 SDK
- Visual Studio Tools for Unreal Engine
- MSVC v143 - VS 2022 C++ x64/x86 build tools

`SimRoomEditor` now builds successfully with Unreal Engine 5.7.

Verified command:

```powershell
& 'C:\Program Files\Epic Games\UE_5.7\Engine\Build\BatchFiles\Build.bat' SimRoomEditor Win64 Development -Project='D:\Code\Games\Unreal Engine Games\SimRoom-1.0\SimRoom1.0.uproject' -WaitMutex -NoHotReload
```

Build result:

```text
Result: Succeeded
```

## Resume Here

Phase 2, starting with Room 1:

1. Build `BP_PushableBox`.
2. Build `BP_PressurePlate`.
3. Build `M_Room01_BoxBasics`.
4. Add room-to-room progression. Room 0 currently ends in a closed exit area with no level transition.

## Known Notes

- `BP_SimRoomGameMode` uses the engine's plain `HUD` class so the native canvas HUD (`ASimRoomHUD`) does not draw on top of `WBP_HUD`.
- `BP_InteractionComponent` was not created: `ASimRoomCharacter` already owns a native `InteractionComponent`.
- The `Pause` input is mapped, but nothing handles it yet. The pause menu is planned for Phase 4.
- Doors and buttons have no sound yet. Sound effects are planned for Phase 5.
- The project remains Blueprint-first: the native code is a reusable base layer for editor-authored Blueprints.
