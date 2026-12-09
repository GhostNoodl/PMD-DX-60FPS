<h1 align="center">Pokémon Mystery Dungeon: Rescue Team DX<br>60 FPS Mod</h1>

<p align="center">
  <b>Silky 60 FPS at normal game speed, with truly smooth dungeon movement.</b><br>
  Built for and tested on <a href="https://github.com/igawa6/peanuts-native">Peanuts Native</a>.
</p>

<p align="center">
  <a href="https://github.com/GhostNoodl/PMD-DX-60FPS/releases/latest"><img alt="Download" src="https://img.shields.io/badge/download-v1.2-ffcb05?style=for-the-badge"></a>
  <img alt="Game version" src="https://img.shields.io/badge/game-1.0.0-3b6fb6?style=for-the-badge">
  <img alt="Frame rate" src="https://img.shields.io/badge/frame%20rate-60%20FPS-4caf50?style=for-the-badge">
  <img alt="License" src="https://img.shields.io/badge/license-MIT-lightgrey?style=for-the-badge">
</p>

<p align="center">
  <img src="screenshots/town-60fps.jpg" alt="Pokémon Square running at 60 FPS" width="49%">
  <img src="screenshots/dungeon-60fps.jpg" alt="Tiny Woods dungeon running at 60 FPS" width="49%">
</p>
<p align="center"><sub>Running on an AYN Odin 3 with Peanuts Native. FPS counter in the top right.</sub></p>

---

The game normally runs at a hard 30 FPS, and simply unlocking the frame rate makes everything run at **double speed**. This mod renders at 60 while keeping the game logic at its original pace, then smooths the parts that would otherwise still look like 30.

| | Vanilla | Naive 60 FPS unlock | This mod |
| --- | :---: | :---: | :---: |
| Frame rate | 30 | 60 | **60** |
| Game speed | Normal | 2x 🏃 | **Normal** |
| Menus and text | Normal | 2x speed | **Normal** |
| Dungeon walking | 30 FPS steps | 2x speed | **Smooth 60 FPS glide** |

## 📋 Requirements

- Your own legally dumped copy of the game. **No game files are included here.**
- Base game **version 1.0.0** only (title ID `01003D200BAA2000`, `main` build ID `CA19D0695861144B8A0FD0C438264A76`). Updates 1.0.1 and 1.0.2 are not supported.
- A device that can hold 60 FPS. Like the original game, the logic is tied to the frame rate, so if the device drops below 60 the game slows down instead of skipping frames.

## 📦 Install (Peanuts Native)

1. Download `PMD-DX-60FPS-v1.2.zip` from the [latest release](https://github.com/GhostNoodl/PMD-DX-60FPS/releases/latest).
2. In Peanuts Native open the game's page, then **Mods & Cheats**, then **Add**, and pick the zip.
3. Enable the mod. Peanuts Native rebuilds the game with the patch applied.

The zip is a standard `exefs` patch (`PMD-DX-60FPS/exefs/<build id>.pchtxt`), so it should also work anywhere else that loads `.pchtxt` files for the 1.0.0 build. Only Peanuts Native has been tested.

## ✨ What it does

| Area | Change |
| --- | --- |
| Frame rate | VSync interval 1 and a 60 FPS target everywhere the game forces 30 |
| Game speed | The native game engine ticks on every other frame, so logic stays at 30 Hz while everything Unity draws runs at 60 |
| Input | Button presses and hold-to-repeat are read in step with the engine tick, so every press registers exactly once and menus scroll at the original speed |
| Menus | The menu task scheduler runs in step with the engine tick, like the original game, so frame-counted menu flows keep their speed |
| Text and timers | Message text waits are doubled only where text is stepped every rendered frame, and code stepped on the engine tick gets two frames of delta time |
| Minimap | Refreshes in step with the engine tick, which fixes icon flicker |
| Dungeon movement | Pokémon, the camera and the rings under Pokémon are shown at the halfway point between engine ticks, so walking is a true 60 FPS glide |

## ⚠️ Known limitations

- Turning on the spot, attack effects and projectiles still update at the engine's 30 Hz. They play at the right speed, they are just not interpolated.
- One crash has been seen in testing (once, about 27 minutes into a session, on a background thread with no mod code involved). The cause is unknown. If you get a crash, please open an issue with the log.
- Tested through normal play in town and dungeons. Every cutscene and boss has not been checked. Reports are welcome.

## 🔧 How it works

The short version: the native game engine only ticks on every other frame, and everything that would look or feel wrong because of that gets its own small fix. The full write-up, with offsets, is in [docs/HOW-IT-WORKS.md](docs/HOW-IT-WORKS.md), and every row of the [patch file](PMD-DX-60FPS/exefs/CA19D0695861144B8A0FD0C438264A76.pchtxt) is commented.

## 🐛 Found a bug?

Open an issue and say where it happened (dungeon, town, cutscene), what you saw, and what device you are on. A short clip helps a lot.

## 📜 Disclaimer

This is an unofficial fan patch, not affiliated with or endorsed by Nintendo, The Pokémon Company or Spike Chunsoft. It contains only original patch code and offsets.

Released under the [MIT License](LICENSE).
