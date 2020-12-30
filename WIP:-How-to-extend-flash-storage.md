# Overview

NOTE: This page is WIP, emulator is actively developing, so some information could be outdated.

By default there is 1 megabyte flash installed in Game & Watch. Some space is used for game save, so total size of roms will be < 1Mb.

If you will try to add roms more that possibly could fit to Flash, you will get this error in the end of build process:
```log
...
Save data:      1253376 bytes
ROM data:       11895600 bytes
Total:          13148976 / 1048576 bytes (plus some metadata).
Error: External flash will overflow!
make[1]: *** [saveflash.ld] Error 255
make: *** [flash_all] Error 2
```

# Extend flash size

It's recommended to use `MX25U12835FM2I-10G` - 16 megabytes flash from Macronix. It will work even with stock FW without any changes.

1. So, first of all, you need to order `MX25U12835FM2I-10G` flash ic, desolder old one and solder a new one.
2. After that, for test you can restore original FW from [backup](https://github.com/ghidraninja/game-and-watch-backup) with `./5_restore.sh`.
3. Add more roms to `roms/nes` or `roms/gb` folder and test that you will get `EXTFLASH overflowed` error with `make -j flash_all`
6. Run `make -j LARGE_FLASH=1 flash_all`. Everything should work fine. Flash programming is going on by chunks of 1MB, so the bigger is image, the longer is process.

P.S. In case of questions, please ask in #support channel in [Discord](https://discord.gg/vVcwrrHTNJ)