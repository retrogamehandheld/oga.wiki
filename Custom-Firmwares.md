The term is a bit of a misnomer, as these are really OS builds but there are a large number announced and/or becoming available for this device. Hopefully this page will help reduce any confusion and answer questions between them, since there are a lot of them and development is moving forward quite rapidly on all of them. Most of these projects are available as sources on GitHub unless otherwise noted. Base OSes include Ubuntu, Debian, Arch, Buildroot, and even a systemd-free option: Void. Plus there's a version of Android under development. 

# Odroid Stock<br>
## [Stock/Default Ubuntu](https://wiki.odroid.com/odroid_go_advance/start#how_to_use_odroid-go-advance) ([GitHub](https://github.com/OtherCrashOverride)):<br>
This is the HardKernel developed "official" firmware for the device. Based on Ubuntu, Emulation Station, and libretro along with standalone emulators, but with custom functionality added to improve the user experience. However, the developer has clearly indicated that this, while usable as a standalone OS, is meant as more of a development sandbox and tool for other OS developers to use, and to source libraries from. <br>


# Top Tier Distributions<br>

## [EmuELEC](https://forum.odroid.com/viewtopic.php?f=193&t=37516) ([GitHub](https://github.com/EmuELEC/EmuELEC),[Wiki](https://github.com/EmuELEC/EmuELEC/wiki)) <br>
This buildroot-based distribution descends from the ELEC (Embedded Linux Entertainment Center) family of Linux OSes, and was originally designed for set-top boxes. It consists of a fork of the advanced FCAMOD version of EmulationStation, RetroArch, and other elements, along with stock's LibGo2 library and some menu-driven CPU governor override options. This OS exposes a huge amount of functionality via menus, and is great for people who want fine control over their systems without needing to crawl under the hood. For better or for worse, EmuELEC is the most "stolen" OS there is for the OGA work-alikes because of it's combination of power and ease of use, so it exists on every clone in existence, having been hacked up and put there by the clone makers themselves. However, these are generally earlier versions, and the official 4.x 64 bit versions are only officially supported on the Odrid Go branded devices at this time.<br>

## [Batocera](https://batocera.org/upgrades/odroidgoa/beta/last/) ([Homepage](https://batocera.org/),[GitHub](https://github.com/batocera-linux/batocera.linux))
A popular retrogaming distribution forked from RecalBox and based on Buildroot, this build is designed to be very lightweight and efficient, and includes a customized fork of the FCAMOD version of EmulationStation. Batocera is still 32 bit on the RK3326 platform but has acceptable performance on most emulators, as well as some features desired by some, such as B to select, A to cancel, and background music enabled by default in the UX. This also has an in-place online updater ported from their other platforms. Batocera also serves as a base for many pre-rolled distributions that include BIOS and ROMs already (naughty naughty). Unlike EmuELEC, Batocera supports the clone platforms as well as the Odroid Go Advance and Super.<br>

## [The Retro Arena](https://forum.odroid.com/viewtopic.php?f=193&t=37281) ([Homepage](https://theretroarena.com/),[GitHub](https://github.com/Retro-Arena)):<br>  
A distribution from The Retro Arena, this build is based on the stock Ubuntu components, with some modifications and additions, including apt-get system updates, and the FCAMOD version of EmulationStation. Support for an ArkOS-style NTFS partition has also been added. <br>

## [ArkOS](http://arkos.hopto.me) <br>
This started off as a fork of The Retro Arena project's Ubuntu-based build, developed and supported by Christian_Haitian with permission from the original project. Initially it was just a supported for the RK2020 and RGB10 clones with an NTFS partition. Since then the author has reanemd it ArkOS (Another RK3326 OS), added a new kernel with exFAT support, online updates, and a new fork of the FCAMOD version of EmulationStation, with added statusbar reporting for volume, brightness, and WiFi status. All of these elements have made ArkOS a unique and desirable build in it's own right.

## [RetroOZ](https://forum.odroid.com/viewtopic.php?p=323411)
This is a fork of ArkOS, and a WIP without a site for now, but it essentially adds OGS support to ArkOS, along with a few other modifications

## [351ELEC](https://github.com/fewtarius/351ELEC)<br>
This is a fork of the EmuELEC sources with some modifications to allow it to work on the RG351p device. This uses a Windows-compatible ROMs partition for faster ROM transfers, and also includes a modified kernel that allows for 1.5 GHz speeds. This branch is still available but has been closed as "stable."


# Second-tier distributions<br>

## [Android - LineageOS](https://forum.odroid.com/viewtopic.php?f=194&t=38293)
One author is working on porting Lineage to the OGA platform and has made a lot of progress, though he still has a ways to go. It's...well, Android. :)

## [GameStation Turbo Advance](https://forum.odroid.com/viewtopic.php?f=193&t=38177)<br>
This build is a distillation of (and based on) the full Debian Buster build, using debootstrap to create a slim Debian install oriented towards an embedded application. Added elements include an X11 backend for graphics, and an attract-mode based frontend rather than the usual EmulationStation. However, there are also major missing items: no SMB support for transferring ROMs onto the system, and configuring WiFi requires editing a config file stored in a Linux file system on your SD card . Unfortunately the author (same author as Debian Buster for OGA) has chosen not to release his sources on GitHub. Ultimately, this build is really only meant for (and only usable by) experienced Linux users with access to a Linux machine to help with the setup, limiting the potential audience.  <br>

## [RetroELEC](https://forum.odroid.com/viewtopic.php?f=193&t=39281)
Another member of the ELEC OS family, this one is more of a combination gaming/multimedia build, based on LibreELEC. While it boots to EmulationStation, it also includes Kodi for multimedia, a Weston desktop (with VNC server and RDP capability), NFS and Flatpak services, and various desktop and multimedia applications. As such, emulator selection is a little more limited but most of the major players are present for use. While the author has not released his source code on GitHub, the sources ARE available on his download page. <br>


# Special-purpose Distributions<br>

## [Debian Buster](https://forum.odroid.com/viewtopic.php?f=193&t=37399)<br>
This is a straight port of the full Debian Buster for ARM64 platforms, and is meant for development and testing rather than local gaming. However, it's also useful for running the Advance as a straight-up SBC, and can theoretically be configured as a (rather heavy) gaming station via APT packages, though the devs justifiably discourage it. In-place updating is provided by apt-get. Unfortunately, the author has not chosen to release his sources on GitHub, unlike most of the other projects available for the Odroid Go Advance.<br>


# Discontinued Distributions<br>

## [RRVL - RetroRoller Void Linux Edition](https://mega.nz/file/XwlUyQiC#Z7I01cVlT8vt3NhJuLuGg5JJPGoMV1CykSunE3Ck_ZY) ([Wiki](https://github.com/valadaa48/retroroller/wiki/RRVL))
This is the slimmest and lightest OGA distribution around, and has become the main OS product of the former RetroRoller project. Based on Void Linux, this build replaces systemd with the much lighter runit (which uses different service commands), and uses a custom launcher module within RetroArch to launch external emulators when necessary, eliminating the need for EmulationStation or any other frontends entirely (though EmulationStation is still available as an installable package, but it's not the FCAMOD version). As this OS is essentially RetroArch, anyone reasonably familiar with RetroArch will have an easy time of things.  Just be warned: Windows file sharing does not function (SFTP is available for file transfers and WiFi can be configured within RetroArch). Unfortunately, the author has archived his GitHub and left DIscord, so this OS is now discontinued.  <br>

## [Lakka](https://anonfiles.com/XdZ251eco2/Lakka-OdroidGoAdvance.arm-2.9-devel-20200304203338-e4d966e-odroidgo2_img/) ([Homepage](http://www.lakka.tv),[GitHub](https://github.com/libretro/Lakka-LibreELEC))
Lakka is another descendent of the ELEC family of OSes, made by the RetroArch team, and consists solely of RetroArch running on a Buildroot Linux base. As such, you'll be limited to libretro emulation cores. This has not proven to be a popular choice on the OGA, possibly because an official release has not yet been made, and possibly because EmuELEC, RetroRoller, and RRVL can boot directly to RetroArch and offer a similar experience to Lakka. As there has been no word from the devs on this build in a very long time, the OGA build of Lakka is considered discontinued. 

## [RetroRoller](https://github.com/valadaa48/retroroller/wiki) ([GitHub](https://github.com/valadaa48/retroroller))
Based on Arch Linux for ARM, this slim OS is subject to a rolling release schedule, rather than major milestone releases (and re-flashes). In addition, the new RetroRoller includes a port of FCAMOD EmulationStation, plus an option to boot right to RetroArch as well as an optional custom NCurses-based launcher. In place updates are provided by Arch's pacman system, and a full system update is accessible via the RetroLauncher menu or EmulationStation's RetroArch menu, as well as via SSH.  

## [RetroRoller Legacy](https://mega.nz/#!e18xSRwQ!-MLRozykgSpnHiGkzuK21LSL5osTs8CqQPpsd6d9O-E) ([GitHub](https://github.com/valadaa48/retroroller_old))
The first couple of versions of RetroRoller were more of an add-on than a seperate build, and added RetroArch in the EmulationStation UI of either stock or The Retro Arena, allowing access to the more complex configurations available. It also includes manual commands for setting the CPU governor to maximum or controlled, and a functional sleep mode. Development has shifted to the new RetroRoller Arch and Void versions. 