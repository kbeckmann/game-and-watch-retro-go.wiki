# Overview

NOTE: This page is WIP, as branch with these changes hasn't merged to `main` yet.
And in general, it requires soldering skills, changes in Makefiles and in general not so easy.

Multi rom support now is developing in [gui](https://github.com/kbeckmann/game-and-watch-retro-go/tree/gui) branch.
By default there is 1 megabyte flash installed in Game & Watch. Some space is used for game save, so total size of roms will be < 1Mb.

If you will try to add roms more that possibly could fit to Flash, you will get this error in the end of build process:
```log
/arm-none-eabi/bin/ld: region `EXTFLASH' overflowed by XXXXXXXX bytes
collect2: error: ld returned 1 exit status
make[1]: *** [build_gb/gb.elf] Error 1
make: *** [flash_all] Error 2
```
Where XXXXXXXX - size of roms that didn't fit.

# Extend flash size

It's recommended to use `MX25U12835FM2I-10G` - 16 megabytes flash from Macronix. It will work even with stock FW without any changes.

1. So, first of all, you need to order `MX25U12835FM2I-10G` flash ic, desolder old one and solder a new one.
2. After that, for test you can restore original FW from [backup](https://github.com/ghidraninja/game-and-watch-backup) with `./5_restore.sh`. NOTE that programing time is increased accordingly to size (takes > 1 min).
3. Add more roms to `roms/nes` folder and test that you will get `EXTFLASH overflowed` error with `make -f Makefile.gb -j flash_all`
4. Add these changes to `Makefile.common` either manually or with `git apply file.diff`
```file.diff
diff --git a/Makefile.common b/Makefile.common
index e25e348..6c7d434 100644
--- a/Makefile.common
+++ b/Makefile.common
@@ -165,7 +165,8 @@ C_DEFS +=  \
 -DVECT_TAB_ITCM \
 -DIS_LITTLE_ENDIAN \
 -D_FORTIFY_SOURCE=1 \
--DDEBUG_RG_ALLOC
+-DDEBUG_RG_ALLOC \
+-DLARGE_FLASH=1
 
 # AS includes
 AS_INCLUDES +=
@@ -204,7 +205,7 @@ LDSCRIPT ?= STM32H7B0VBTx_FLASH.ld
 # libraries
 LIBS = -lc -lm -lnosys
 LIBDIR +=
-LDFLAGS += $(MCU) -specs=nano.specs -T$(LDSCRIPT) $(LIBDIR) $(LIBS) -Wl,-Map=$(BUILD_DIR)/$(TARGET).map,--cref -Wl,--gc-sections
+LDFLAGS += $(MCU) -specs=nano.specs -T$(LDSCRIPT) $(LIBDIR) $(LIBS) -Wl,-Map=$(BUILD_DIR)/$(TARGET).map,--cref,--defsym=LARGE_FLASH=1 -Wl,--gc-sections
 
 # default action: build all
 all: $(BUILD_DIR)/$(TARGET).elf $(BUILD_DIR)/$(TARGET).hex $(BUILD_DIR)/$(TARGET)_extflash.bin
@@ -286,7 +287,7 @@ flashx: $(BUILD_DIR)/$(TARGET).elf
 .PHONY: flashx
 
 
-FLASHLOADER ?= ../game-and-watch-flashloader/flash.sh
+FLASHLOADER ?= ../game-and-watch-flashloader/flash_multi.sh
 flash_extmem: $(BUILD_DIR)/$(TARGET)_extflash.bin
 	$(FLASHLOADER) $(BUILD_DIR)/$(TARGET)_extflash.bin
 .PHONY: flash_extmem
```
5. Patch `game-and-watch-flashloader` as well. **Don't forget to recompile it after with `make -j`**
```file.diff
diff --git a/Core/Src/main.c b/Core/Src/main.c
index fcf9a4b..f63ce82 100644
--- a/Core/Src/main.c
+++ b/Core/Src/main.c
@@ -68,7 +68,7 @@ __attribute__((used)) __attribute__((section (".persistent"))) uint32_t program_
 // Size of the flash
 // TODO: Make configurable from openocd
 // Number of address bits. 20=1M, 24=16M
-uint32_t program_device_size = 20;
+uint32_t program_device_size = 24;
 
 
 /* USER CODE END PV */
```
NOTE: on macOS you need also change `flash_multi.sh`, check diff below
```macos.diff
diff --git a/flash_multi.sh b/flash_multi.sh
index 2a0ae78..d035470 100755
--- a/flash_multi.sh
+++ b/flash_multi.sh
@@ -21,7 +21,7 @@ if [[ $# -gt 2 ]]; then
     SIZE=$3
 fi
 
-FILESIZE=$(stat -c%s $IMAGE)
+FILESIZE=$(stat -f%z $IMAGE)
 CHUNKS=$(( FILESIZE / (1024*1024) ))
 SIZE=$((FILESIZE))
```
6. Run `make -f Makefile.gb -j clean` and then again `make -f Makefile.gb -j flash_all`. Everything should work fine. Flash programming is going on by chunks of 1MB, so the bigger is image, the longer is process.

P.S. In case of questions, please ask in #support channel in [Discord](https://discord.gg/vVcwrrHTNJ)