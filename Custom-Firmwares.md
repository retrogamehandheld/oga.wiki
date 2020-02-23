The term is a bit of a misnomer, as these are really OS builds but there are a large number announced and/or becoming available for this device. Hopefully this page will help reduce any confusion and answer questions between them.

## [Stock/Default](https://wiki.odroid.com/odroid_go_advance/start#how_to_use_odroid-go-advance):<br>
This is the HardKernel developed "official" firmware for the device. Based on Ubuntu 18.04 LTS (AARM64) via debootstrap (for a sub-minimal install), Emulation Station, and libretro along with standalone emulators, but with custom functionality added to improve the user experience. However, the developer has clearly indicated that this, while usable as a standalone OS, is meant to be a base for others to develop their own bulds for the device, and may always be somewhat behind in emulator support. 

## [The Retro Arena](https://forum.odroid.com/viewtopic.php?f=193&t=37281):<br>  
[Homepage](https://theretroarena.com/)<br>
A distribution from The Retro Arena (a noteworthly SBC development team), based on HardKernel's stock OS and kernel, but with additional emulators and tweaks to improve the user experience. As this OS builds off of stock rather than starting from scratch, it's fairly advanced compared to the others. However, so far it's the only OS building off of stock. It includes several stock features like save state on exit, auto-resume state on restart, and access to the ROM and config paths via SMB when attached to a network.

## [Val's RetroArch build](https://mega.nz/#!L58SHQpK!21IuPmPpLyIlJkvT2xBT0DjUZMUVdEMhlyC-j0vFN44) <br>
Another stock based build, this one adds RetroArch in the EmulationStation UI, allowing one to use RetroArch directly, including all of the more complex configurations. It doesn't have an official name yet but it does exist. :)

## [EmuELEC](https://forum.odroid.com/viewtopic.php?f=193&t=37516):<br>
[Home Page](https://github.com/EmuELEC/EmuELEC)<br>
This distribution descends originally from the ELEC (Embedded Linux Entertainment Center) family of Linux OSes. EmulationStation, libretro, and other emulators are added on top. The ELEC projects are extremely slim, lightweight Linux distros intended to provide "just enough OS" to run the applications intended, and no more, making for an extremely light Linux layer. This is still an Alpha build according to the devs; it started off on AmLogic set-top-boxes and still has some elements left over from there in their Go Advance build, but they are working hard to remove them. However, they are the first to have an in place updater that doesn't require a reflash. 

## [Batocera](https://batocera.org/):<br>
A popular retrogaming distribution forked from RecalBox and based on Buildroot, this build is designed to be very lightweight and efficient. It's still 32 bit but has acceptable or better performance on most emulators, and buildroot-based Linuxes are essentially embedded firmware, they're so light. 

## [Debian Buster](https://forum.odroid.com/viewtopic.php?f=193&t=37399):<br>
This is a straight port of the full Debian Buster for ARM64 platforms, and is meant for development and testing rather than local gaming. However, it's also useful for running the Advance as a straight-up SBC, and can theoretically be configured as a (rather heavy) gaming station via APT packages. Don't expect the best gaming performance, though this would make a fine development environment for development directly on the device (or as a pocket server, among many other potential uses).

## Upcoming - [Lakka](http://www.lakka.tv/):<br>
Lakka is another descendent of the ELEC family of OSes, but this one uses RetroArch for a user frontend rather than Emulation Station. If you're a fan of RetroArch and it's unified configurations and controls, this is the OS build for you, though you'll be limited to libretro emulation cores in eschange for that configuration and feature convenience. 