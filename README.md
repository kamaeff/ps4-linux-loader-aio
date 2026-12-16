# Latest PS4 Linux payloads with latest initramfs and kernel built in

You just launch a payload and it runs kernel (bzImage) and initramfs itself without the need to download and store them separately.  
If you want to easily update your exsiting installation to the latest versions of payloads, kernel and initramfs, then probably this project is for you.  
[Downloads](../../releases/tag/latest)

This repository contains a workflow that regularly checks for the latest versions of
- [PS4 Linux Payloads (ArabPixel/ps4-linux-loader)](https://github.com/ArabPixel/ps4-linux-loader)
- [Strawberry Linux Kernel (rmuxnet/linux)](https://gitlab.com/rmuxnet/linux)
- [gaycorp/thebe-initramfs](https://gitlab.com/gaycorp/thebe-initramfs)

When the new version for any of these is available, it builds a new set of payloads that have kernel and initramfs built in.  

Additionally, `aeolia-internal` payloads are built, which include an older version of the kernel (Strawberry 7.1.7), compatible with Aeolia internal storage.  
This is a temporary measure until Aeolia internal storage is fixed upstream.

# Which one should I download?

TL;DR: most probably you want [linux-general-32mb.elf](../../releases/download/latest/linux-general-32mb.elf); but if you are on Aeolia with internal installation, check out [linux-aeolia-internal-1024mb.elf](../../releases/download/latest/linux-aeolia-internal-1024mb.elf).

#### .elf vs .bin
Some reports say `.elf` have higher success rate. 
For me both `.elf` and `.bin` work fine with GoldHEN, I see no difference.  
If you're not sure, try both.

#### southbridge: aeolia and installation: internal
If your south bridge is Aeolia and you want to run Linux from PS4 internal HDD, then choose any of `linux-aeolia-internal-*`.
Numbers in file name mean amount of megabytes of RAM dedicated to video memory. E.g. if you choose `linux-aeolia-internal-1024mb`, then your PS4 memory (8GB) splits into VRAM(1GB) and RAM(7GB). 1024mb or less is recommended during installation. 2048mb is fine for daily usage.

#### any other southbrigde (or aeolia with external installation)
For any combination of southbridge and installation method except Aeolia + Internal, choose any of `linux-general-32mb`, `linux-slopmax-32mb`, `linux-server-32mb`, `linux-slopium-32mb`.  
If you don't know which one of them you actually need, just download `linux-general-32mb`.  
Newer versions of Strawberry kernel suppport dynamic VRAM allocation, so you don't need different VRAM options like with `linux-aeolia-*` build. If your system needs more video memory, it just takes it from existing RAM.  

What do `general`, `slopmax`, `server`, `slopium` mean? These are different Strawberry kernel configurations optimized for different needs:
- `general` is optimized for everyday desktop use
- `slopmax` is same as `general`, but also supports virtualization
- `server` is optimized for server needs
- `slopium` is same as `server`, but also supports virtualization

#### I want custom kernel configuration
If you want to build a kernel with custom config, then this project is not for you (currently). But you can do it normal way by building the kernel yourself and using separate files for kernel (`bzImage`) and initramfs (`initramfs.cpio.gz`).  
Source code and downloads for this are [Strawberry Linux Kernel (rmuxnet/linux)](https://gitlab.com/rmuxnet/linux) and [gaycorp/thebe-initramfs](https://gitlab.com/gaycorp/thebe-initramfs).  
Original payloads are [PS4 Linux Payloads (ArabPixel's mirror with source code)](https://github.com/ArabPixel/ps4-linux-loader) and [downloads (ArabPixel's WebKitty)](https://github.com/ArabPixel/WebKitty/tree/main/includes/payloads/Linux).

# credits 

- GattoDev and kamaeff(me) – [thebe-initramfs](https://gitlab.com/gaycorp/thebe-initramfs)

For other projects let me just copypaste.

## [PS4 Linux Loader](https://github.com/ArabPixel/ps4-linux-loader/tree/master#credits)
* marcan, shuffle2, eeply, rancido, valeryy, ethylamine, Joonie86 (Linux)
* sleirsgoevy (For the script and better exploit FW 672) 
* AlAzif / KiwiDog / Specter / Celesteblue / ChendoChap / zecoxao / SocraticBliss / ctn123 (Exploit and Fun Stuff for the Console)
* bestpig / EchoStretch / EinTim23 / tihmstar / ArabPixel (Offsets)
* rmuxnet / ArabPixel (For making this loader firmware/southbridge agnostic)
* ps4boot (For the original project)
* Contributors
* others ...


## [Strawberry](https://gitlab.com/rmuxnet/linux#credits)

### PS4 Linux

- fail0verflow, the original ps4 linux
- whitehax0r, the original 5.4 baikal bringup (ps4-linux-baikal). this opened the door
- crashniels, the ps4 tree this is based on
- Package (feeRnt), original 6.15 aeolia and belize source, mt7668 wifi, ci and lots of bridge fixes
- Blyadimir, uart, usb, display, endless testing. this work wouldnt exist without him
- deWaardt, baikal hardware maintainer, early tests
- leg (eclipsed.starr, dreams-of-formaldehyde), bzImage uploads, coordination
- M H (mircoho), ioremap, ethernet and apcie fixes
- Anthony Maniatopoulos (manya4090, Manya3084), gladius gpu setup and the smu through samu, testing and logs
- Regie Vorkman (TheVorkMan, Regus Prime), dmi strings and testing
- Comfy702, mt7668 bluetooth on baikal

### Loader

- marcan, shuffle2, eeply, rancido, valeryy, ethylamine, Joonie86 (linux)
- sleirsgoevy, AlAzif, KiwiDog, Specter, Celesteblue, ChendoChap, zecoxao, SocraticBliss, ctn123 (exploits)
- bestpig, EchoStretch, EinTim23, tihmstar, ArabPixel (offsets)
- ArabPixel and me, firmware and southbridge agnostic loader

### Initramfs and guide

- GattoDev, [thebe-Initramfs](https://gitlab.com/vanillitefroyo/thebe-initramfs)
- DionKill, [ps4 linux setup guide](https://dionkill.github.io/ps4-linux-tutorial/)

### Team

- devs: arabpixel (ArabPixel), packagebob (feeRnt), bjhabibie
- coordination: eclipsed.starr (dreams-of-formaldehyde), hnoobi (TheVorkMan), vanillitefroyo

### Testers

- baikal: blyadimir., dewaardt, ss6530, isitnull., shyxuo, zarbok., vanixidk (vanixvanixvanix), jhuhblya, mechanical, kingabut, izanhower, sgtxkitkat, rodrigo, sudofrontman, fluffysheep
- belize: adanielg18 (angeldanielguerrerocarrera), gattodev_real (GattoDev-debug), angheloisfish, wondermine, nadaman, razzle, hnoobi (TheVorkMan), vanillitefroyo
- aeolia: rmuxnet (me), diema, lupusetflos, bjhabibie
- testers and logs: bozo.ozod, erkki_69_men.com, Bbang, gryoza, fleur, TheGreekOne, felix_suicide, tteons, Scrooge

### Special thanks

- syrianclippy, emotional support

### Maintainer

- me, Dievas (7xkq / rmux)
