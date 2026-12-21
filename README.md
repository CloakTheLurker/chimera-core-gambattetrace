# chimera-core-gambatte

A core for [Chimera](https://github.com/ToolAssisted-run/chimera), the
frontend for tool-assisted speedruns, for the **Game Boy** and the **Game Boy
Color**. It is built on libgambatte from
[Gambatte-Speedrun](https://github.com/pokemon-speedrunning/gambatte-core),
the Game Boy emulator speedrunners use, and produces one file,
`GambatteTrace.chimeraCore`, that goes in Chimera's `cores` folder.

## Status

Published: [v1.0.0 (GambatteTrace 1.0.0)](https://github.com/CloakTheLurker/chimera-core-gambattetrace/releases)
and nightlies, each with x86_64 and aarch64 packages built and tested by
CI. The package runs on Windows, Linux and macOS.

- Four consoles: the Game Boy, the Game Boy Color, a Game Boy Advance
  running Game Boy Color games, and the Super Game Boy 2.
- Game Boy Link: two, three or four of them joined by link cables, each
  with its own game, as BizHawk's Gambatte Link does (trading and battling
  in Pokemon, for instance).
- Gambatte's own 3,000-odd hardware tests give, through the core, exactly
  the results upstream's own test runner gives.
- Debugger tools: Trace Logger, CPU Registers, and breakpoints and
  watchpoints with values and replacement (see
  [Debugger tools](#debugger-tools)).
- Tried: Pokemon Gold, Prince of Persia, Super Mario Bros. Deluxe, Kirby's
  Star Stacker and Bugs Bunny Crazy Castle II, each for 2,000 frames from
  the boot ROM, in the sandbox and natively, and Pokemon Gold in Chimera's
  window and on Windows. No game was played through.
- The link cable was tried with test programs of this repository's that
  talk through it, and with a Pokemon trade: two Pokemon Golds, linked,
  go to the Cable Club and trade Cyndaquil for Pidgey. No link battle
  and no other link game has been tried.
- Not there: the Game Boy Printer, the Game Boy Camera's picture
  and the infrared port's other end.

## Photosensitive epilepsy warning

Running this repository's tests flashes images on screen: the gate
(`waterbox/run-gate.sh`) and the frontend script
(`tests/run-frontend.sh`) run the test cartridge, which changes
images every frame, and any games in `tests/games-local/`, for
thousands of frames. If you have photosensitive epilepsy, do not
watch a test run: let it finish unattended, or skip it. Games
themselves can flash too, as they do on the hardware.

## What you bring

- A game: a `.gb` or `.gbc` file, or a `.sgb` file for the Super Game Boy;
  for a Game Boy Link machine, one for each Game Boy (the same game twice is
  fine).
- The boot ROM of the console you choose, which is Nintendo's: `dmg_boot.bin`
  (Game Boy), `cgb_boot.bin` (Game Boy Color), `agb_boot.bin` (Game Boy
  Advance) or `sgb2_boot.bin` (Super Game Boy 2). With the Boot ROM setting
  off none is needed: the game starts at once, in the state the boot ROM
  would have left.

## Buttons and settings

- **Buttons**: Up, Down, Left, Right, Start, Select, B and A. The Super Game
  Boy has four controllers, P1 to P4. **Power** turns the console off and
  on again.
- **Model**: which console, chosen with the machine in the New Project
  window: one of the four, or a Game Boy Link machine of two, three or four.
- **P1 Game Boy** to **P4 Game Boy**: on a Game Boy Link machine, which
  console each is (Game Boy, Game Boy Color or Game Boy Advance). The New
  Project window picks the Game Boy Color for a `.gbc` game.
- **On a Game Boy Link machine**: a pad and a Power for each Game Boy, and
  Toggle Link Connection, which pulls the cables out and puts them back.
  With three or four Game Boys, Toggle Link Shift and Toggle Link Spacing
  change which are joined, as in BizHawk. The screens are side by side.
- **Boot ROM**: on (the console's own start-up, with the logo) or off.

The cartridge's clock (Pokemon Gold, Silver and Crystal have one) counts the
console's own time, so a movie replays the same.

Emulator > Export Save Data writes the cartridge's battery memory, with the
clock's registers after it, as Gambatte writes it (for each Game Boy of a
link machine, "P2 <game>.sav" and so on); a project can start from one.

RAM Watch and RAM Search read the work memory (WRAM), the video memory, the
cartridge's memory, the sprite table (OAM), the high memory (HRAM), the
cartridge's ROM, and the 64 KB the processor sees (the system bus); on a
link machine, each Game Boy's ("P2 WRAM").

## Debugger tools

- **Trace Logger**: shows every instruction the processor executes, with its
  PC, opcode and operand bytes, decoded instruction, and the register state
  beside it. On a link machine each line starts with `P1` to `P4`.
- **CPU Registers**: shows ten registers for each Game Boy (A, F, B, C, D,
  E, H, L, SP, PC) and can write them; on a link machine they are named
  `P1 A` to `P4 PC`.
- **Breakpoints and watchpoints**: watch execute, read and write accesses on
  each Game Boy's system bus (one scope per Game Boy). A watch is one
  address (up to 64 addresses a kind on each Game Boy) or every address; a
  full table is refused rather than silently dropping a watch. A read or
  write hit reports the byte read or about to be written and can replace
  it. Each hit names the instruction that made it; accesses with no
  instruction of their own, such as an interrupt's stack pushes, report the
  previous instruction's address. A hit arrives during the frame and does
  not stop the machine. Watching every address costs a call per access, so
  for every instruction the Trace Logger is cheaper. A read watch does not
  see `LDH A,(a8)` and `LDH A,(C)`, which libgambatte reads through its fast
  I/O path. Watches survive a savestate load in the same session; a new
  machine starts with none until the frontend adds them again.

Tracing and watches have been run on this repository's test programs, not
on a game. The Trace Logger window test runs under CSX (1.8.1 or later) and
skips under the Qt window, whose Lua has no trace library. Breakpoints and
watchpoints have been exercised through the engine's callback path, not
driven from a frontend window.

## Building and testing

[docs/BUILDING.md](docs/BUILDING.md) has every step. [docs/PLAN.md](docs/PLAN.md)
is the design log: what was decided, why, and what was measured.
[docs/TRACING-PLAN.md](docs/TRACING-PLAN.md) is the CPU tracer plan and
records what each milestone added and how it was tested.

## Licence

This repository's own code is MIT. libgambatte is under the GNU GPL 2, and
the package, which holds it, is under the GPL 2. See [LICENSE](LICENSE).
