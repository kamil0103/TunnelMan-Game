# TunnelMan Game

A C++/OpenGL game, shown here as a class project demo. Dig through the oil field and collect every barrel of oil to finish a level, while avoiding falling boulders and protesters. You start with three lives.

![Gameplay](https://media.giphy.com/media/IRTMxr67Hj9VHCqnym/giphy.gif)

This repository merges two projects built on the same course framework:

- [kamil0103/TunnelMan-Game](https://github.com/kamil0103/TunnelMan-Game): the game logic (code credited to Jaehyeong Lee, 2018) and the Visual Studio project
- [Sittiphat/UCLA-CS-32-TunnelMan-Game](https://github.com/Sittiphat/UCLA-CS-32-TunnelMan-Game): the sprites, sounds and Windows DLLs

## Documentation and browser version

[Technical guide · Guía técnica](docs/TunnelMan.md) covers the C++ implementation, worked examples and checks for each mechanic. It was written from this fork for the COMP SCI 30 retrospective.

The [web branch](https://github.com/kamil0103/TunnelMan-Game/tree/web) contains the standalone browser edition. Download `TunnelMan.html` and open it in a browser with WebAssembly support. Append `#es` for Spanish. The credits below apply to both editions.

## Controls

| Key | Action |
| --- | --- |
| Arrow keys, WASD or 8/4/2/6 | Turn, move and dig |
| Space | Squirt water at protesters |
| Tab or T | Drop gold to bribe a protester |
| Z | Use a sonar kit to reveal nearby oil and gold |
| Esc | Give up this life and restart the level |
| F / R | Step one tick at a time / resume |
| Q | Quit |

## Build and run

### Linux

Needs CMake, a C++ compiler, freeglut and GLU (Arch/CachyOS: `sudo pacman -S --needed base-devel cmake freeglut glu`).

```
cmake -B build
cmake --build build
cd build && ./TunnelMan
```

There is no sound on Linux.

### Windows

Open `TunnelMan.vcxproj` in Visual Studio and build **Debug | Win32** (the only configuration with the libraries set up). For sound, copy the irrKlang SDK's headers into an `irrKlang/` folder here; without them the game builds but is silent.

## Credits

TunnelMan began as a programming assignment for UCLA's COM SCI 32 (Introduction to Computer Science II) and has since been used in courses at other universities. This version is adapted from existing work for a class:

- **Assignment, course framework, sprites and sounds:** UCLA COM SCI 32 course materials
- **Game logic:** based on code by Jaehyeong Lee (2018)
- **Asset package and Windows DLLs:** from the Sittiphat repository (commits by Jesse Narkmanee)
- **Libraries:** freeglut and irrKlang, under their own licenses

This repository is for demonstration and has no open-source license. The code and assets belong to their respective authors.
