Once more, the original 48 KiB SG-1000 ROM had no mapper, so I had to arrange the modules in a way to make it work on a system that doesn't allow for a 48 KiB mapperless ROM.

So I set the code and libraries in bank 0 (and it barely fits after some massaging) and the game data in bank 1, and music & SFX data in the last bank only (which is mapped only when needed).

Building this isn't hard at all: first, we need to create the module with the music & SFX data that will go into bank 2 (that will be paged in only when needed, and paged out again immediately after).

We'll use the assets2banks utility:

```
python assets2banks.py ogt/ntsc --compile --singleheader
```

This will create an assets2banks.h header file and a bank2.rel compiled object module.

Then we compile the code modules:

```
# set the SDCC variable to the location of your compiler bin folder:
SDCC=~/SMS/sdcc4.2/bin

${SDCC}/sdcc -c -mz80 -D TARGET_CV engine/breakable.c
${SDCC}/sdcc -c -mz80 -D TARGET_CV engine/cocos.c
${SDCC}/sdcc -c -mz80 -D TARGET_CV engine/enengine.c
${SDCC}/sdcc -c -mz80 -D TARGET_CV engine/general.c
${SDCC}/sdcc -c -mz80 -D TARGET_CV engine/player.c
${SDCC}/sdcc -c -mz80 -D TARGET_CV engine/printer.c
${SDCC}/sdcc -c -mz80 -D TARGET_CV engine/propellers.c
${SDCC}/sdcc -c -mz80 -D TARGET_CV engine/tile_chac_chac.c

${SDCC}/sdcc -c -mz80 -D TARGET_CV utils/delay.c
${SDCC}/sdcc -c -mz80 -D TARGET_CV utils/memfill.c
${SDCC}/sdcc -c -mz80 -D TARGET_CV utils/rand.c
${SDCC}/sdcc -c -mz80 -D TARGET_CV utils/unpacker.c
${SDCC}/sdcc -c -mz80 -D TARGET_CV utils/unrle.c

${SDCC}/sdcc -c -mz80 -D TARGET_CV add_functions.c
${SDCC}/sdcc -c -mz80 -D TARGET_CV game.c
```

Then compile the data modules into bank 1 (this bank will be paged out when we need to access the music data, and paged in again immediately after):

```
${SDCC}/sdcc -c -mz80 --codeseg BANK1 assets/map0.c
${SDCC}/sdcc -c -mz80 --codeseg BANK1 assets/map1.c
${SDCC}/sdcc -c -mz80 --codeseg BANK1 assets/map2.c
${SDCC}/sdcc -c -mz80 --codeseg BANK1 assets/map3.c
${SDCC}/sdcc -c -mz80 --codeseg BANK1 assets/enems0.c
${SDCC}/sdcc -c -mz80 --codeseg BANK1 assets/enems1.c
${SDCC}/sdcc -c -mz80 --codeseg BANK1 assets/enems2.c
${SDCC}/sdcc -c -mz80 --codeseg BANK1 assets/enems3.c
${SDCC}/sdcc -c -mz80 --codeseg BANK1 assets/tileset.c
${SDCC}/sdcc -c -mz80 --codeseg BANK1 assets/spriteset.c
```

Now we have to link all the modules we just compiled with devkitSMS' crt0_cv module and PSGlib_CV.lib and SGlib_CV library:

```
${SDCC}/sdcc -o CherilPerils.ihx -mz80 --no-std-crt0 --code-loc 0x8080 --data-loc 0x6000 -Wl-b_BANK1=0x1C000 -Wl-b_BANK2=0x2C000 ../../crt0/crt0_cv.rel game.rel add_functions.rel breakable.rel cocos.rel enengine.rel general.rel player.rel printer.rel propellers.rel tile_chac_chac.rel delay.rel memfill.rel rand.rel unpacker.rel unrle.rel spriteset.rel tileset.rel enems0.rel enems1.rel enems2.rel enems3.rel map0.rel map1.rel map2.rel map3.rel ../../PSGlib/PSGlib_CV.lib ../../SGlib/SGlib_CV.lib bank2.rel
```

Then we create the final ROM:
```
makecvmc CherilPerils.ihx CherilPerils.rom
```

