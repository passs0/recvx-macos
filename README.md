<p align="center">
  <img src="assets/icon_mac.png" width="160" height="160" alt="Resident Evil Code: Veronica X Cover" />
</p>

<h1 align="center">recvx-macos</h1>

<p align="center">
  Native Apple Silicon macOS port of <em>Resident Evil Code: Veronica X</em> (PS2) with RECVX Builder, MetalFX/HDR rendering, modern cameras, randomizers, RetroAchievements, and online co-op.
</p>

<p align="center">
  <a href="https://github.com/passs0/recvx-macos/releases/latest"><img src="https://img.shields.io/github/v/release/passs0/recvx-macos?label=Latest%20Release&color=007AFF" alt="Latest Release" /></a>
  <img src="https://img.shields.io/badge/macOS-14.0%2B%20%7C%20Apple%20Silicon-black?logo=apple" alt="macOS 14.0+ | Apple Silicon" />
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-green" alt="MIT License" /></a>
</p>

<p align="center">
  <img src="assets/preview.png" width="600" alt="RECVX Builder" />
</p>

---

## What it does

- **RECVX Builder (`MakeRecvxApp.command`):** Native Swift macOS app builder (`-Osize`) that checks dependencies, compiles the port (`MinSizeRel`) without Xcode, generates cover-art icons, strips binaries (`strip -rSTx`), and packages **`Resident Evil Code - Veronica X.app`** in `/Applications` (targeting macOS 13.0+, with the `.iso` optionally bundled inside so you can delete the original file).
- **Native macOS UI & display polish:** Native macOS Settings (`F1`) and Cheats (`F2`) windows (Co-op, Achievements, Extras, and control rebinding stay in the in-game menus/overlays), Metal Performance HUD, Apple Game Mode support, Retina-aware scaling, auto-hiding cursor, `F11` native fullscreen, original PS2 defaults for non-graphics enhancements, and OTS aim snap when Aim Assist is enabled.
- **Graphics, Metal & cameras:** MetalFX Spatial Upscaling, EDR HDR output, VRR / ProMotion frame pacing, widescreen, up to `8×` internal resolution, FXAA/SMAA anti-aliasing, Smoother Motion (60 FPS / Display Rate / Adaptive), per-pixel lighting, rechargeable flashlight (`L`) with screen-space shadows, wet surfaces, enhanced fog with light glow/beam, ambient occlusion, bloom, colour grading, `16×` anisotropic filtering, faster alpha-tested strip rendering, Benchmark & Recommended Settings, optional HUD, PCSX2 HD texture packs, and three camera modes (Fixed, Over Shoulder, First Person).
- **Randomizers, RetroAchievements & online co-op:** RetroAchievements support (native macOS networking and Keychain sign-in), quick knife, Always Have Knife, weapon shortcuts, door-skip options, built-in BioRand seed generator with full-name spoiler log and Door Map, enemy/cast randomizers, Co-op Hub 3D lobby (`MULTIPLAYER > HUB`), and two-player co-op over LAN or internet room codes.
- **Asset imports:** Optional character, voice, and language imports from your own copies of *Resident Evil Outbreak File #2*, *Umbrella Chronicles*, *Darkside Chronicles*, and *Code: Veronica* (Dreamcast).

## Supported ISO

Provide your own legally dumped US PS2 disc image of *Resident Evil Code: Veronica X* (**SLUS-20184**). RECVX Builder accepts `.iso` files; launching `recvx` directly from the CLI also supports `.chd` images. No game data is included.

## Install

Requires an Apple Silicon Mac (macOS 14.0+ to run RECVX Builder; packaged `.app` bundles target macOS 13.0+), Xcode Command Line Tools (`xcode-select --install`), plus CMake and Ninja (`brew install cmake ninja`, or auto-installed inside RECVX Builder).

Download a prebuilt `macos-arm64` CLI archive from [Releases](https://github.com/passs0/recvx-macos/releases/latest) (note: `v0.8.4` carries the latest prebuilt archive; `v0.9.1` is currently source-only), or build the standalone `.app` from source:

```zsh
git clone --recursive https://github.com/passs0/recvx-macos.git && cd recvx-macos
./MakeRecvxApp.command
```

Or build the CLI binary directly:

```zsh
cmake -B build -G Ninja -DRECVX_64BIT=ON -DCMAKE_BUILD_TYPE=MinSizeRel
cmake --build build --target recvx
strip -rSTx build/pc/recvx
./build/pc/recvx /path/to/SLUS-20184.iso
```

*(If you omit the disc path on CLI launch, a file picker asks on first launch and saves the path in `save/recvx.ini` next to the executable—or `./save/recvx.ini` if `./save` exists in your working directory. Packaged `.app` builds store settings and saves in `~/Library/Application Support/RECVX/save/recvx.ini`.)*

## Controls & Shortcuts

- **`F1`:** Settings window (native macOS window)
- **`F2`:** Cheats window (native macOS window)
- **`F3`:** Co-op window
- **`F5`:** Cycle camera mode (Fixed, Over Shoulder, First Person)
- **`F6`:** Cutscene log (when launched with `--dev`)
- **`F7`:** Toggle Classic PS2 / Modern mode
- **`F8`:** BioRand spoiler log
- **`F9`:** Import window
- **`F11`:** Toggle fullscreen
- **`L`:** Toggle rechargeable flashlight

## Documentation

- [User Guide](docs/USER_GUIDE.md) — settings, controls, saves, cheats, HD texture packs, benchmark, troubleshooting
- [Menus](docs/MENUS.md) — settings, game setup, pause menu
- [Co-op](docs/COOP.md) — hosting, joining, shared loot, trading
- [Co-op Hub](docs/HUB.md) — public 3D lobby to meet players and list or join games
- [Third Person](docs/THIRDPERSON.md) — Over Shoulder and First Person cameras
- [Modding & BioRand](docs/modding/README.md) — custom rooms and randomizer packs
- [Developer Architecture](docs/ARCHITECTURE.md)

## Credits

- **[aikatore/recvx-enhanced-port](https://github.com/aikatore/recvx-enhanced-port)** and **[AshfordFamily/recvx-decomp](https://github.com/AshfordFamily/recvx-decomp)**: Upstream enhanced PC port and decompilation.
- **[camybiohazard/Project-Veronica](https://github.com/camybiohazard/Project-Veronica)**: Ported renderer optimizations, per-pixel lighting, rechargeable flashlight, screen-space shadows, wet surfaces, enhanced fog, ambient occlusion, bloom, colour grading, anisotropic filtering, Always Have Knife, Antarctic elevator door fix, and RetroAchievements integration.
- **Libraries:** [SDL 3](https://github.com/libsdl-org/SDL), [Dear ImGui](https://github.com/ocornut/imgui), [rcheevos](https://github.com/RetroAchievements/rcheevos), [miniupnpc and libnatpmp](https://github.com/miniupnp), [Monocypher](https://github.com/LoupVaillant/Monocypher), [zstd](https://github.com/facebook/zstd), [xxHash](https://github.com/Cyan4973/xxHash), and [bcdec](https://github.com/iOrange/bcdec) (see [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)).
- Built with [Google Antigravity](https://antigravity.google) — macOS RECVX Builder, native macOS Settings/Cheats windows, MetalFX/HDR/Game Mode bridge, Keychain/HTTP RetroAchievements integration, and ISO bundling on top of upstream `recvx-enhanced-port`, steered and playtested by hand.

## License

[MIT](LICENSE)
