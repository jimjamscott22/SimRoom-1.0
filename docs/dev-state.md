# Development State

**Last updated:** December 31, 2026

## Current Phase

Phase 2: Core Puzzles. Rooms 0, 1 and 2 are playable in sequence.

## Resume Here

Paused after Room 2. Room 3 has not been started.

**Git state**

- Room 2 is committed as `27ff4c7` on `feature/phase-2-room2`.
- The branches are stacked: `main` ← `feature/phase-1-room0` ← `feature/phase-2-room1` ← `feature/phase-2-room2`. None of the feature branches are merged. `main` and `feature/phase-2-room2` are pushed to GitHub; the Room 0 and Room 1 branches exist only locally, but their commits are included in the pushed Room 2 branch.
- Start Room 3 on a new branch from `feature/phase-2-room2`, unless the stack has been merged to `main` first.

**Next: Room 3**

1. Build `BP_TimedDoor` as a child of `BP_Door`. It opens when activated and closes after a set time, with a visible countdown or warning. See "Timed Door System" in `docs/implementation-plan.md` and `docs/spec-sheet.md`.
2. Build `M_Room03_TimedChallenge` with a short route from the button to the door, and tune the timer.
3. Add a `BP_LevelExit` to Room 2 with `NextLevel` set to `M_Room03_TimedChallenge`. Room 2's exit area is currently a dead end.

Watch for: the player must be able to retry. A `OneShot` button works only once, and a `Toggle` button sends `Deactivate` on every second press, which `BP_Door` ignores unless `bCloseOnDeactivate` is on. `BP_TimedDoor` needs to restart its timer on either signal, or the button needs a repeatable mode.

**Still to check by hand**

- Mouse look and pushing boxes at an angle. The simulated tests only covered straight pushes.
- Playing Rooms 0 to 2 in one run. Each room link was tested separately.
- Whether the "HOLD BOTH PLATES DOWN" sign in Room 2 is readable from the entrance. It looked faint in a screenshot.

**Editor setup**

- Open `SimRoom10.uproject` in Unreal Engine 5.9. The Unreal MCP server runs inside the editor at `http://127.0.0.1:8000/mcp`, so the editor must be open before Claude Code (`.mcp.json`) or Codex (`.codex/config.toml`) can use it. Update both files if the port changes.
- If actor icons are missing in the viewport, press `G` to leave game view.

## Room 2 (December 29, 2026)

- `BP_TriggerRelay`: activates `LinkedTargets` only while at least `RequiredInputs` different sources are active. Set `RequiredInputs` to the number of inputs for "all", or 1 for "any". Invisible in game.
- `BP_IndicatorLamp`: red when off, green when on. Each plate links to its own lamp beside the door as well as to the relay.
- `M_Room02_PlateCombination`: two boxes, two plates, one door. Box A is pushed forward, box B sideways. One button resets both boxes.
- Room 1 now leads to Room 2.

Verified in play-in-editor with simulated key input:

- Leaving Room 1 loads Room 2, and the HUD is recreated.
- One plate alone lights its lamp and leaves the door closed.
- Both plates open the door, and the player can walk out.
- With one box placed, standing on the other plate opens the door, but it closes before the player can reach it.
- The reset button returns both boxes, including from corners, and works repeatedly.

## Room 1 (December 29, 2026)

- `BP_PushableBox`: physics box. `Weight` (kg) is tunable per instance. Implements the triggerable interface, so any linked button resets it to its start position.
- `BP_PressurePlate`: adds up the player's `PlayerWeight` and the mass of any physics object on it, and activates `LinkedTargets` while the total is at least `RequiredWeight`.
- `BP_LevelExit`: opens the map named in `NextLevel` when the player enters. Does nothing if the name is `None`.
- `M_Room01_BoxBasics`: box, plate and door in a straight line, a curb that stops the box on the plate, and a reset button. The door has `bCloseOnDeactivate` enabled.
- Room 0 now leads to Room 1.

Verified in play-in-editor with simulated key input:

- Leaving Room 0 loads Room 1, and the HUD is recreated.
- Pushing the box onto the plate opens the door and keeps it open; the player can walk out.
- Holding forward for 4 seconds does not push the box past the plate.
- The player alone opens the door only while standing on the plate, and cannot reach the door before it closes.
- The reset button returns the box, including from a corner, and works repeatedly.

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

## Known Notes

- `BP_SimRoomGameMode` uses the engine's plain `HUD` class so the native canvas HUD (`ASimRoomHUD`) does not draw on top of `WBP_HUD`.
- `BP_InteractionComponent` was not created: `ASimRoomCharacter` already owns a native `InteractionComponent`.
- The `Pause` input is mapped, but nothing handles it yet. The pause menu is planned for Phase 4.
- Doors and buttons have no sound yet. Sound effects are planned for Phase 5.
- The project remains Blueprint-first: the native code is a reusable base layer for editor-authored Blueprints.
- `BP_LevelExit` stores the next map as a name, which Unreal does not track as a reference. Update `NextLevel` when renaming a map, and list the maps under Project Settings > Packaging before packaging a build.
- Placed boxes keep their own copy of the physics settings. After changing damping on `BP_PushableBox`, check or replace boxes that are already placed.
