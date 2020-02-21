The term is a bit of a misnomer, as these are really OS builds but there are a large number announced and/or becoming available for this device. Hopefully this page will help reduce any confusion and answer questions between them.

## [Stock/Default](https://wiki.odroid.com/odroid_go_advance/start#how_to_use_odroid-go-advance):<br>
This is the HardKernel developed "official" firmware for the device. Based on Ubuntu 18.04 LTS (AARM64), Emulation Station, and libretro along with standalone emulators, but with custom functionality added to improve the user experience, including SMB access to the ROM path. It also includes a file manager to copy ROMs and save states from/to a USB storage device, and global state save-on-exit and load-on-start.

## [The Retro Arena](https://theretroarena.com/):<br>
A distribution from The Retro Arena, based on HardKernel's stock OS and kernel, but with additional emulators and tweaks to improve the user experience. As this OS builds off of stock rather than starting from scratch, it's fairly advanced compared to the others.

## [Batocera](https://batocera.org/):<br>
A popular retrogaming distribution forked from RecalBox, this build is designed to be very lightweight and efficient (built using Buildroot), but is still 32 bit.

## [EmuELEC](https://github.com/EmuELEC/EmuELEC):<br>
This distribution descends originally from the ELEC (Embedded Linux Entertainment Center) family of Linux OSes. EmulationStation, libretro, and other emulators are added on top. The ELEC projects are extremely slim, lightweight Linux distros intended to provide "just enough OS" to run the applications intended, and no more. The team had originally intended for this to be a 64 bit distribution but it is currently 32 bit.

## [Debian Buster](https://forum.odroid.com/viewtopic.php?f=193&t=37399):<br>
This is a straight port of the full Debian Buster for ARM64 platforms, and is meant for development and testing rather than local gaming. However, it's also useful for running the Advance as a straight-up SBC, and can theoretically be configured as a (rather heavy) gaming station via APT packages. 

## Rumored - [Lakka](http://www.lakka.tv/):<br>
Laaka is another descendent of the ELEC family of OSes, but this one uses RetroArch for a user frontend rather than Emulation Station. So far Lakka builds for ARM are all 32 bit, but with the related EmuELEC trying to gain ARM64 support, Lakka might also. 