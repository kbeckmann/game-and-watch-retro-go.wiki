This is a placeholder for a developer guide.

This should contain information about the architecture, what pieces are needed to integrate new emulators and quirks that are not obvious.

# Proposed items to describe
## audience
## Architecture
### Things to know (links)

  hardware platform

  STM32h7 overview

  relevant STM apllication notes

  video processing, double buffer and shadow register

### memory partitioning

RAM

internal flash and external flash

### overview of main program and lauch of an emulator

### description of ’main’ emulator

init,keys, audio and video mechanism

## tips

how to measure time execution ?

how to add trace and monitor ?

watchdog consideration

## Good practice : development environment setup

Visual studio code to debug under Linux an emulator

## Debug on target

First make sure to build and program your device with `make flash`.

Then in one terminal, run `make openocd` to start openocd and connect to the target.

In another, run `make gdb` to start gdb and attach to the target through openocd.

To print the stdout log buffer, execute `printf "%s", logbuf` inside gdb.