# How it works

The game is Unity (IL2CPP) with a statically linked native engine that is purely frame-stepped: it ignores delta time and advances one step per call. The patch:

1. Sets VSync and target frame rate to 60.
2. Redirects the two calls to `GameSystem._FixedUpdate` to a small stub that only runs the native tick when `Time.frameCount` is even.
3. Keeps everything that the original game stepped once per frame in step with the engine tick: input sampling, the UI task scheduler and the minimap. See "Three clocks" below.
4. Hooks the spot where the engine writes model positions (inlined in `NativeController.UpdateFromNaitve`) and the dungeon camera position. On a tick frame the object is shown halfway between its old and new position, and on the following frame at the new position. Moves larger than 2 units (warps, floor changes) snap instead.
5. Makes the ring anchor under each Pokémon follow the displayed position instead of the engine position.

All added code lives in debug functions the retail game never calls (`GameSystem.SetFrameRate`, `DrawFPSUpdate`, `DrawMemoryUpdate`, `DebugFpsInfo.GetString`, `DebugMemoryInfo.GetString`). Every patch row is commented in the `.pchtxt`.

## Three clocks

C# code in this game is stepped by three different drivers, and at 60 FPS they no longer agree unless the patch makes them:

- **The engine fiber** (`MainFiberUnity.UpdateMainFiber`, inside the tick) runs dungeon dialogs such as the main menu, level-up and learn-a-move flows. It runs at 30 Hz.
- **The UI task scheduler** (`GameSystem.UpdateTask_`) runs almost every menu. The patch gates it to even frames, so it also runs at 30 Hz, as in the original game.
- **Ordinary Unity scripts** (town characters, NPC talk, tweens, animation) run at 60 Hz.

Three things follow from that:

- **Input.** Button edges last one frame. `InputSystem.Update` now runs on even frames only, right before the tick, and the edge fields are cleared on odd frames. Every reader, at either rate, sees each press exactly once, and the original repeat timing applies unchanged.
- **Text.** `MessageWindow.Notice` is a nested coroutine, so its speed follows whoever steps the caller. A flag byte is set while the tick or the task scheduler is running. The three frame compares in the text coroutine double their wait only when the flag is clear, which means only when stepped at 60 Hz.
- **Delta time.** Code stepped at 30 Hz would see one 60 FPS frame of `Time.deltaTime` per step and its timers would run at half speed. `Time.get_deltaTime` returns twice the value while the flag is set.

The stubs that set the flag tail-call into the game and clear it from the callee's epilogue, so no extra stack frame sits between game functions while they run.

## Patch map

Offsets are image offsets in `main` 1.0.0 (the `.pchtxt` uses `@flag offset_shift 0x100`).

| Offset | Function | Purpose |
| --- | --- | --- |
| `0x721DC0`, `0x721DCC` | `GameSystem.Awake` | VSync 1, target 60 |
| `0x7237E8`, `0x723808`, `0x723814` | `GameSystem.Update` | VSync 1, target 60 (re-applied every frame by the game) |
| `0x7281A8`, `0x7281B4` | Bootstrap coroutine | VSync 1, target 60 |
| `0x72369C`, `0x723700`, `0x722E2C` | `GameSystem.Update`, `_FixedUpdate` | Tick runs on even frames only, with the tick-rate flag set for its duration |
| `0x7235D0`, `0x723DD4` | `GameSystem.Update`, `UpdateTask_` | UI task scheduler runs on even frames only, with the flag set |
| `0x723528` | `GameSystem.Update` | `InputSystem.Update` on even frames, edges cleared on odd frames |
| `0x8F5FB0`, `0x8F61AC` | `InputSystem.Update` | Tap timers count two frames of time per update |
| `0xE2FF7C`, `0xE3119C`, `0xE30084` | Message window coroutine | Frame waits doubled only when the flag is clear |
| `0x162A930` | `Time.get_deltaTime` | Doubled while the flag is set |
| `0x8699D0` | `AutoMap.Update` | Runs on even frames only |
| `0xB932D0` | `NativeController.UpdateFromNaitve` | Model position write goes through the midpoint stub |
| `0xB9BCA0` | `ModelBase.LastUpdate` | Applies the final position one frame later |
| `0x88CA48`, `0x88D080` | `MainCamera` | Same midpoint trick for the dungeon camera |
| `0xBA1BB0`, `0xBA1D10` | `NormalModel.Update` / `LastUpdate` | Ring anchor follows the displayed position |

Stub code lives at `0x722BA0`, `0x723270` to `0x7232EC`, `0x723310` to `0x7233D8`, `0x98F8A0` to `0x98F94C` and `0x98FF80` to `0x990090`. The flag byte is the method-init flag of the unused `DrawFPSUpdate` (`0x4D287B9`).

## Ideas for later

- Interpolate rotation (the inlined `SetRotate` right after the position write).
- Interpolate effects and projectiles.
- Port to game versions 1.0.1 and 1.0.2.
