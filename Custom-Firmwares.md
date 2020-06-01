The term is a bit of a misnomer, as these are really OS builds but there are a large number announced and/or becoming available for this device. Hopefully this page will help reduce any confusion and answer questions between them, since there are a lot of them and development is moving forward quite rapidly on all of them. Most of these projects are available as sources on GitHub unless otherwise noted. 

# Odroid Stock<br>
## [Stock/Default Ubuntu](https://wiki.odroid.com/odroid_go_advance/start#how_to_use_odroid-go-advance) ([GitHub](https://github.com/OtherCrashOverride)):<br>
This is the HardKernel developed "official" firmware for the device. Based on Ubuntu, Emulation Station, and libretro along with standalone emulators, but with custom functionality added to improve the user experience. However, the developer has clearly indicated that this, while usable as a standalone OS, is meant as more of a development sandbox and tool for other OS developers to use. 

# Top Tier Distributions<br>
## RetroRoller 3.0 ([GitHub](https://github.com/valadaa48/retroroller))
Based on Arch Linux for ARM, the entire image is subject to a rolling release schedule, rather than major milestone releases. In addition, the new RetroRoller includes a port of the advanced EmulationStation from EmuELEC/Batocera, as well as a slick custom NCurses-based launcher, while still providing a hybrid 32/64 bit environment to run all of the best performing emulators, including N64 and Dreamcast. In addition, all the software, including the RetroArch cores, have been re-compiled to be hyper-optimized for the platform. In place updates are provided by Arch's pacman system. This OS is in the final stages of testing.  

## [The Retro Arena](https://forum.odroid.com/viewtopic.php?f=193&t=37281) ([Homepage](https://theretroarena.com/),[GitHub](https://github.com/Retro-Arena)):<br>  
A distribution from The Retro Arena, originally based on HardKernel's stock OS and kernel, but also incorporating the original RetroRoller by default (with the author's permission). This is probably the best choice for people looking for a "pick up and go" OS image for their Go Advance, as it's extremely simple and straightforward to use. 

## [EmuELEC](https://forum.odroid.com/viewtopic.php?f=193&t=37516) ([GitHub](https://github.com/EmuELEC/EmuELEC),[Wiki](https://github.com/EmuELEC/EmuELEC/wiki))<br>
This buildroot-based distribution descends from the ELEC (Embedded Linux Entertainment Center) family of Linux OSes. an advanced customized EmulationStation, RetroArch, and other elements are added on top, along with stock's LibGo2 library and RetroRoller's CPU governor override options. This OS is probably the most ideal one for those who like to tweak their setups, as a huge number of configuration options are exposed via the custom EmulationStation menu system. In-place updating is a simple matter of placing an updater package in the proper directory and rebooting. 

## [GameStation Turbo Advance](https://forum.odroid.com/viewtopic.php?f=193&t=38177)<br>
This build is a distillation of (and based on) the full Debian Buster build, using debootstrap in the same way that stock does, but applied to Debian rather than Ubuntu. Added elements include an X11 backend for graphics, and an attract-mode based frontend rather than the usual EmulationStation. However, there are also major missing items: no SMB support for transferring ROMs onto the system, and configuring WiFi requires editing a config file on your SD card (which has a Linux filesystem on it). In-place updating is provided by apt-get. Unfortunately the author (same author as Debian Buster for OGA) has chosen not to release his sources on GitHub. Ultimately, this build is really only meant for (and only usable by) experienced Linux users with access to a Linux machine to help with the setup. 

# Second-tier distributions<br>
## [Batocera](https://batocera.org/upgrades/odroidgoa/beta/last/) ([Homepage](https://batocera.org/),[GitHub](https://github.com/batocera-linux/batocera.linux))
A popular retrogaming distribution forked from RecalBox and based on Buildroot, this build is designed to be very lightweight and efficient. It's still 32 bit but has acceptable performance on most emulators, and buildroot-based Linuxes are essentially embedded firmware, they're so light. This also has an in-place updater ported from their other platforms. Batocera is very popular for set-top boxes but was quickly eclipsed by other distributions on the OGA. 

## [Lakka](https://anonfiles.com/XdZ251eco2/Lakka-OdroidGoAdvance.arm-2.9-devel-20200304203338-e4d966e-odroidgo2_img/) ([Homepage](http://www.lakka.tv),[GitHub](https://github.com/libretro/Lakka-LibreELEC))
Lakka is another descendent of the ELEC family of OSes, but this one uses RetroArch for a user frontend rather than Emulation Station. If you're a fan of RetroArch and it's unified configurations and controls, this is the OS build for you, though you'll be limited to libretro emulation cores in exchange for that configuration and feature convenience. This is a nice alternative to RetroRoller if you don't like that one for some reason, or prefer buildroot over Ubuntu. However, it has not proven to be a popular choice on the OGA, possibly because an official release was never made. 

# Special-purpose Distributions<br>
## [Debian Buster](https://forum.odroid.com/viewtopic.php?f=193&t=37399)<br>
This is a straight port of the full Debian Buster for ARM64 platforms, and is meant for development and testing rather than local gaming. However, it's also useful for running the Advance as a straight-up SBC, and can theoretically be configured as a (rather heavy) gaming station via APT packages, though the devs justifiably discourage it. In-place updating is provided by apt-get. Unfortunately, the author has not chosen to release his sources on GitHub, unlike most of the other projects available for the Odroid Go Advance.


# Discontinued Distributions<br>
## [RetroRoller](https://mega.nz/#!e18xSRwQ!-MLRozykgSpnHiGkzuK21LSL5osTs8CqQPpsd6d9O-E) ([GitHub](https://github.com/valadaa48/retroroller_old))
The first couple of versions of RR were more of an add-on than a seperate build, and added RetroArch in the EmulationStation UI of either stock or The Retro Arena, allowing access to the more complex configurations available. It also includes manual commands for setting the CPU governor to maximum or controlled, and a functional sleep mode. Development has shifted to the new RetroRoller3. 