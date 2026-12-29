# Pro Pinball: Fantastic Journey on PS5

A PlayStation 5 port of **Pro Pinball: Fantastic Journey** (Cunning Developments / Empire, PC CD), made by statically
recompiling the original Windows program to C and running it on a small Win32/DirectX compatibility layer.

**This repository contains no game code or data.** You need your own copy of the game. The recompiled C is generated
locally from your files and is never committed.

> Status: plays well on a PS5 (homebrew, jailbroken consoles only). See [Status](#status).

## Requirements

- Your own Pro Pinball: Fantastic Journey CD ([or an image of it](https://archive.org/download/pro-pinball-fantastic-journey-cd-expert)).
- A PS5 that runs homebrew titles.
- A build machine with Docker, CMake 3.25+, Ninja and Python 3 (macOS on Apple silicon was used; Linux should work).
- The shared PS5 toolchain Docker volume with PS5_Vulkan, the ps5-payload SDK, RADV and the signing tool. It is built by
  my DiRT 3 port's `./build.sh toolchain` and reused here. The default volume is `gt4ps5-build-data`;
  `BUILD_VOLUME=<name>` selects another.

## Game files

Put these in `game/FJ/`:

| File | Where it comes from |
| --- | --- |
| `dat/` | the CD |
| `FJOURNEY.EXE` | packed inside the CD's `Setup.EXE` (a Wise installer); install the game or unpack it |
| `PICN1113.DLL` | the same installer (the Pegasus image decoder) |
| `PICN13.DLL` | the same installer (its loader) |
| `winst.cfg` | a text file containing `Eng`, as the installer writes for English |

## Build

```sh
# 1. The recompiler (x86-32 PE -> C). Zydis is fetched by CMake.
cmake -S tools/lifter-build -B build/host
cmake --build build/host --target recomp

# 2. Translate FJOURNEY.EXE and the image decoder into generated/
tools/lift-all.sh game/FJ

# 3. The PS5 title, then the game files into it
./build.sh title
./build.sh package
```

`./build.sh title` prints linker errors from its first compile step (that executable has no PS5 glue). That is expected:
the title step links the glue in and ends with `title: ...`.

Copy `dist/PPSA99822` to `/data/homebrew/PPSA99822` on the console, rescan and launch.

## Using a release

Unzip it, copy `PPSA99822` to `/data/homebrew/`, then put `dat/`, `FJOURNEY.EXE`, `PICN1113.DLL` and `winst.cfg` (see
[Game files](#game-files)) into its `FJ/` folder. Only the exact English executables the port was made from are accepted.
Releases are made with `tools/package-release.sh <version>`.

## Controls

| Action | Pad |
| --- | --- |
| Left / right flipper | L1 or L2 / R1 or R2 |
| Start a game | Triangle |
| Launch ball, select | Cross |
| Nudge | left stick (left, right, up); Square also nudges up |
| Pause, back | Options or Circle |
| Menus | D-pad |
| Change view | Touchpad button |
| Performance panel | L3 + R3 |

**High-score initials:** an on-screen keyboard opens when the game asks for them. D-pad, stick or flippers move, Cross
selects, Square deletes, Triangle is a space, Circle closes it and leaves the game's own flipper method. Scores are saved
as soon as they are entered (the game itself only writes them when quit from its menu).

## Files on the console

Everything the port writes goes to `data/` inside the title folder: `fj.log` (last run; `fj.prev.log` the one before)
and the game's `install/game.dat` (high scores and settings). Please include `fj.log` when reporting a problem.

## Status

Works on a console: the table, play with the controller, the on-screen keyboard and saved high scores.

Not verified or not done:

- Screen modes above 640x480 are offered to the game but untested.
- Only the English installation has been tried.
- Long sessions and multiplayer turns are untested.

## Host build (debugging)

```sh
cmake -S . -B build/fj -G Ninja && cmake --build build/fj
tools/host-run.sh tools/start-game.keys 66 55,61
```

It runs headless, or with a window if CMake finds SDL3.

## Layout

```
tools/recomp/   the recompiler          tools/lift-all.sh   translate the game
runtime/        CPU, memory, PE loader  tools/container/    steps run in the build container
shims/          Win32 and DirectX       config/             functions the port hooks
platform/       host and PS5 backends   ps5/                PS5 glue and title metadata
third_party/    minimp3, stb_truetype, Liberation Sans      art/   optional console artwork
```

## Legal

Pro Pinball and Fantastic Journey belong to their owners. This project is unofficial and unaffiliated, distributes none of
the game and requires you to own it. Read [`LICENSING.md`](LICENSING.md): code written for this port is MIT, but the recompiler and runtime come from a project
with no licence. Third-party parts are listed in [`NOTICE.md`](NOTICE.md).
