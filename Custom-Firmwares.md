The term is a bit of a misnomer, as these are really OS builds but there are a large number announced and/or becoming available for this device. Hopefully this page will help reduce any confusion and answer questions between them.

## [Stock/Default](https://wiki.odroid.com/odroid_go_advance/start#how_to_use_odroid-go-advance):<br>
This is the HardKernel developed "official" firmware for the device. Based on Ubuntu 18.04 LTS (AARM64) via debootstrap (for a sub-minimal install), Emulation Station, and libretro along with standalone emulators, but with custom functionality added to improve the user experience. However, the developer has clearly indicated that this, while usable as a standalone OS, is meant to be a base for others to develop their own bulds for the device. It's usable by end users but is mainly a vehicle for development of a base and libraries for other distributions to use (such s LibGo2). 

## [The Retro Arena](https://forum.odroid.com/viewtopic.php?f=193&t=37281):<br>  
[Homepage](https://theretroarena.com/)<br>
A distribution from The Retro Arena (a noteworthly SBC development team), based on HardKernel's stock OS and kernel, but with additional emulators and tweaks to further improve the user experience. It includes several stock features like save state on exit, auto-resume state on restart, and access to the ROM and config paths via SMB when attached to a network, but has a lot more preconfigured emulators and a better handheld theme as default. This is probably the best choice for people looking for a "pick up and go" OS image for their Go Advance. 

## [RetroRoller](https://mega.nz/#!e18xSRwQ!-MLRozykgSpnHiGkzuK21LSL5osTs8CqQPpsd6d9O-E)<br>
[GitHub page](https://github.com/valadaa48/retroroller)<br>
Another stock based build, this one adds RetroArch in the EmulationStation UI, allowing one to use RetroArch directly, including all of the more complex configurations, or start it core-by-core via EmulationStation. This works a lot like EmuELEC or Batocera, but is based on the HardKernel-provided Ubuntu kernel and minimal build, which is a very differently optimized environment.

## [EmuELEC](https://forum.odroid.com/viewtopic.php?f=193&t=37516):<br>
[Home Page](https://github.com/EmuELEC/EmuELEC)<br>
[Wiki Pages](https://github.com/EmuELEC/EmuELEC/wiki)<br>
This buildroot-based distribution descends originally from the ELEC (Embedded Linux Entertainment Center) family of Linux OSes. EmulationStation, RetroArch, and elements from Batocera are added on top, al0ong with stock's LibGo2 library. The ELEC projects are extremely slim, lightweight Linux distros intended to provide "just enough OS" to run the applications intended, and no more. This OS is probably the most ideal one for those who like to tweak their setups, as it requires tweaking to get the best out of the system. it's also one of the builds that has an in-place updater system. 

## [Batocera](https://batocera.org/upgrades/odroidgoa/beta/last/):<br>
[Home Page](https://batocera.org/)<br>
A popular retrogaming distribution forked from RecalBox and based on Buildroot, this build is designed to be very lightweight and efficient. It's still 32 bit but has acceptable or better performance on most emulators, and buildroot-based Linuxes are essentially embedded firmware, they're so light. This also has an in-place updater.

## [Debian Buster](https://forum.odroid.com/viewtopic.php?f=193&t=37399):<br>
This is a straight port of the full Debian Buster for ARM64 platforms, and is meant for development and testing rather than local gaming. However, it's also useful for running the Advance as a straight-up SBC, and can theoretically be configured as a (rather heavy) gaming station via APT packages, though the devs justifiably discourage it. This would make a fine development environment for development directly on the device (or as a pocket server, among many other potential uses). In-place updating is provided by apt-get. 

## [Lakka](https://anonfiles.com/XdZ251eco2/Lakka-OdroidGoAdvance.arm-2.9-devel-20200304203338-e4d966e-odroidgo2_img/):<br>
[Homepage](http://www.lakka.tv)<br>
Lakka is another descendent of the ELEC family of OSes, but this one uses RetroArch for a user frontend rather than Emulation Station. If you're a fan of RetroArch and it's unified configurations and controls, this is the OS build for you, though you'll be limited to libretro emulation cores in exchange for that configuration and feature convenience. This is a nice alternative to RetroRoller if you don't like that one for some reason, or prefer buildroot over Ubuntu. 