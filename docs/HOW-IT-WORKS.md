# How it works

The game is Unity (IL2CPP) with a statically linked native engine that is purely frame-stepped: it ignores delta time and advances one step per call. The patch:

1. Sets VSync and target frame rate to 60.
2. Redirects the two calls to `GameSystem._FixedUpdate` to a small stub that only runs the native tick when `Time.frameCount` is even.
3. Fixes C# code that counts frames (input repeat, message window) and C# code that consumes per-tick requests from the engine (minimap).
4. Hooks the spot where the engine writes model positions (inlined in `NativeController.UpdateFromNaitve`) and the dungeon camera position. On a tick frame the object is shown halfway between its old and new position, and on the following frame at the new position. Moves larger than 2 units (warps, floor changes) snap instead.
5. Makes the ring anchor under each Pokémon follow the displayed position instead of the engine position.

All added code lives in debug functions the retail game never calls (`GameSystem.SetFrameRate`, `DrawFPSUpdate`, `DrawMemoryUpdate`, `DebugFpsInfo.GetString`). Every patch row is commented in the `.pchtxt`.

## Patch map

Offsets are image offsets in `main` 1.0.0 (the `.pchtxt` uses `@flag offset_shift 0x100`).

| Offset | Function | Purpose |
| --- | --- | --- |
| `0x721DC0`, `0x721DCC` | `GameSystem.Awake` | VSync 1, target 60 |
| `0x7237E8`, `0x723808`, `0x723814` | `GameSystem.Update` | VSync 1, target 60 (re-applied every frame by the game) |
| `0x7281A8`, `0x7281B4` | Bootstrap coroutine | VSync 1, target 60 |
| `0x72369C`, `0x723700` | `GameSystem.Update` | Calls to `_FixedUpdate` go through the even-frame stub |
| `0x8F6024`, `0x8F6028` | `InputSystem.Update` | Key repeat: start after 16 frames, then every 4 |
| `0xE2FF7C`, `0xE3119C`, `0xE30084` | Message window coroutine | Frame waits doubled |
| `0x8699D0` | `AutoMap.Update` | Runs on even frames only |
| `0xB932D0` | `NativeController.UpdateFromNaitve` | Model position write goes through the midpoint stub |
| `0xB9BCA0` | `ModelBase.LastUpdate` | Applies the final position one frame later |
| `0x88CA48`, `0x88D080` | `MainCamera` | Same midpoint trick for the dungeon camera |
| `0xBA1BB0`, `0xBA1D10` | `NormalModel.Update` / `LastUpdate` | Ring anchor follows the displayed position |

Stub code lives at `0x722BA0`, `0x723240` to `0x7232EC`, `0x723310` to `0x7233D8` and `0x98F8A0` to `0x98F94C`.

## Ideas for later

- Interpolate rotation (the inlined `SetRotate` right after the position write).
- Interpolate effects and projectiles.
- Port to game versions 1.0.1 and 1.0.2.
