# C64-Minesweeper
Minesweeper for the Commodore 64, written in 6502 assembly

## Overview
After programming Minesweeper in Java, I felt like trying something completely
different, and started working on a 6502 assembly version of Minesweeper for the
Commodroe 64. The first mostly-functional version of this program was completed 
in about three days, and much more work has been done since.

C64-Minesweeper supports boards with 3-12 rows and 4-20 columns, and any number
of mines that does not exceed rows*columns-9.

## Building from source
Use the [cc65](https://cc65.github.io/) assembler, cl65, to build the C64
executable with the command `cl65 -o mine.prg -t c64 minesweeper.asm`.

## Running on modern systems
Use a Commodore 64 emulator such as [VICE](https://vice-emu.sourceforge.io/).
With VICE, right click the mine.prg file and open with VICE, or use the
command `x64sc mine.prg`.
