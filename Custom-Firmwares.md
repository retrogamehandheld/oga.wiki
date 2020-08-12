The term is a bit of a misnomer, as these are really OS builds but there are a large number announced and/or becoming available for this device. Hopefully this page will help reduce any confusion and answer questions between them, since there are a lot of them and development is moving forward quite rapidly on all of them. Most of these projects are available as sources on GitHub unless otherwise noted. Base OSes include Ubuntu, Debian, Arch, Buildroot, and even a systemd-free option: Void. Plus there's a version of Android under development. 

# Odroid Stock<br>
## [Stock/Default Ubuntu](https://wiki.odroid.com/odroid_go_advance/start#how_to_use_odroid-go-advance) ([GitHub](https://github.com/OtherCrashOverride)):<br>
This is the HardKernel developed "official" firmware for the device. Based on Ubuntu, Emulation Station, and libretro along with standalone emulators, but with custom functionality added to improve the user experience. However, the developer has clearly indicated that this, while usable as a standalone OS, is meant as more of a development sandbox and tool for other OS developers to use, and to source libraries from. <br>
**Compatibility: Odroid Go Advance, Odroid Go Advance Black Edition**

# Top Tier Distributions<br>
## [RetroRoller](https://github.com/valadaa48/retroroller/wiki) ([GitHub](https://github.com/valadaa48/retroroller))
Based on Arch Linux for ARM, this slim OS is subject to a rolling release schedule, rather than major milestone releases (and re-flashes). In addition, the new RetroRoller includes a port of the advanced EmulationStation from EmuELEC/Batocera, plus an option to boot right to RetroArch as well as an optional custom NCurses-based launcher. RetroRoller provides a hybrid 32/64 bit environment as well as an optional enhanced CPU governor that allows speeds from 400 MHz all the way to 1.5 GHz. In addition, all the software, including the RetroArch cores, have been re-compiled to be optimized for the platform. In place updates are provided by Arch's pacman system, and a full system update is accessible via the RetroLauncher menu or EmulationStation's RetroArch menu, as well as via SSH. While meant for fairly technical folks, this OS has proven to be reasonably easy to use for people with only light-to-moderate technical skills. However those looking for a 100% hassle-free setup would be well advised to look at RetroArena or EmuELEC instead. <br>
**Compatibility: Odroid Go Advance, Odroid Go Advance Black Edition**<br>
**Partially usable with PowKiddy RGB10 but not supported, requires hotkey reconfiguration**

## [The Retro Arena](https://forum.odroid.com/viewtopic.php?f=193&t=37281) ([Homepage](https://theretroarena.com/),[GitHub](https://github.com/Retro-Arena)):<br>  
A distribution from The Retro Arena, there are now actually two parallel versions: one originally based on HardKernel's stock OS and kernel (Ubuntu), plus the original RetroRoller, while the Arch version trades the stock Ubuntu underpinnings for RetroRoller3's Arch Linux system. This is probably the best choice for people looking for a "pick up and go" OS image for their Go Advance, as both images are intended to be extremely simple and straightforward to use, and offer high system support and compatibility. The Arch version is slimmer but also slightly more tinkerer-oriented.  Updates are currently limited to the RetroArch cores and are handled within RetroArch itself. <br>
**Compatibility: Odroid Go Advance, Odroid Go Advance Black Edition**<br>
**RK2020 supported by third party only, no official support**

## [EmuELEC](https://forum.odroid.com/viewtopic.php?f=193&t=37516) ([GitHub](https://github.com/EmuELEC/EmuELEC),[Wiki](https://github.com/EmuELEC/EmuELEC/wiki))<br>
This buildroot-based distribution descends from the ELEC (Embedded Linux Entertainment Center) family of Linux OSes, and was originally designed for set-top boxes. It consists of an advanced customized EmulationStation (sourced from Batocera and further modified), RetroArch, and other elements, along with stock's LibGo2 library and some menu-driven CPU governor override options. This OS exposes a huge amount of functionality via menus, and is great for people who want fine control over their systems without needing to crawl under the hood. In-place updating is a simple matter of placing an updater package in the proper directory and rebooting. Note that while EmuELEC uses a 64 bit kernel, it's 32 bit userland is limited to 32 bit applications (buildroot can't support multiple architectures). <br>
**Compatibility: Odroid Go Advance, Odroid Go Advance Black Edition**<br>
**Comes with RK2020 and PowKiddy RGB10 but those devices are not supported by author**

## [Android - LineageOS](https://forum.odroid.com/viewtopic.php?f=194&t=38293)
One author is working on porting Lineage to the OGA platform and has made a lot of progress, though he still has a ways to go. It's...well, Android. :)

# Second-tier distributions<br>

## [RRVL - RetroRoller Void Linux Edition](https://mega.nz/file/XwlUyQiC#Z7I01cVlT8vt3NhJuLuGg5JJPGoMV1CykSunE3Ck_ZY) ([Wiki](https://github.com/valadaa48/retroroller/wiki/RRVL))
RetroRoller taken one step further, this is the slimmest and lightest OGA distribution around. Based on Void Linux, this build replaces systemd with the much lighter runit (which uses different service commands), and uses a custom launcher module within RetroArch to launch external emulators when necessary, eliminating the need for  EmulationStation or any other frontends entirely. This distribution is definitely for the reasonably technical, and not for the faint of heart, as Void is not a commonly used Linux distribution, and Windows file sharing does not function (SFTP is available for file transfers). This is also a rolling release, and updates are provided by Void's xbps package system. <br>
**Compatibility: Odroid Go Advance, Odroid Go Advance Black Edition**<br>
**Theoretically usable with any device with custom button config but only supported on Odroid devices**

## [TheRA-NTFS](http://rk2020.wtfix.com/)
This is a fork of The Retro Arena project's Ubuntu-based build, developed and supported by Christian_Haitian with permission from the original project. As the name implies, the build adds NTFS support to the existing kernel, and makes an NTFS partition available to write ROMs to from a Windows machine. In addition, the author has chosen to support the RK2020 OGA-clone device, so that those buying it would not be stuck with an unsupported EmuELEC as their only OS choice. 

## [Batocera](https://batocera.org/upgrades/odroidgoa/beta/last/) ([Homepage](https://batocera.org/),[GitHub](https://github.com/batocera-linux/batocera.linux))
A popular retrogaming distribution forked from RecalBox and based on Buildroot, this build is designed to be very lightweight and efficient, and is in fact the source of EmuELEC's advanced version of EmulationStation. Batocera is 100% 32 bit (unlike EmuELEC's hybrid 64 bit kernel and 32 bit userspace) but has acceptable performance on most emulators, as well as some features desired by some, such as B to select, A to cancel, and background music enabled by default in the UX. This also has an in-place online updater ported from their other platforms. While Batocera is not a terribly popular OGA distribution on it's own, it does serve as a base for many pre-rolled distributions that include BIOS and ROMs already.  <br>
**Compatibility: Odroid Go Advance, Odroid Go Advance Black Edition**

## [GameStation Turbo Advance](https://forum.odroid.com/viewtopic.php?f=193&t=38177)<br>
This build is a distillation of (and based on) the full Debian Buster build, using debootstrap to create a slim Debian install oriented towards an embedded application. Added elements include an X11 backend for graphics, and an attract-mode based frontend rather than the usual EmulationStation. However, there are also major missing items: no SMB support for transferring ROMs onto the system, and configuring WiFi requires editing a config file stored in a Linux file system on your SD card . Unfortunately the author (same author as Debian Buster for OGA) has chosen not to release his sources on GitHub. Ultimately, this build is really only meant for (and only usable by) experienced Linux users with access to a Linux machine to help with the setup, limiting the potential audience.  <br>
**Compatibility: Odroid Go Advance, Odroid Go Advance Black Edition**

## [RetroELEC](https://forum.odroid.com/viewtopic.php?f=193&t=39281)
Another member of the ELEC OS family, this one is more of a combination gaming/multimedia build, based on LibreELEC. While it boots to EmulationStation, it also includes Kodi for multimedia, a Weston desktop (with VNC server and RDP capability), NFS and Flatpak services, and various desktop and multimedia applications. As such, emulator selection is a little more limited but most of the major players are present for use. While the author has not released his source code on GitHub, the sources ARE available on his download page. <br>
**Compatibility: Odroid Go Advance, Odroid Go Advance Black Edition**

# Special-purpose Distributions<br>
## [Debian Buster](https://forum.odroid.com/viewtopic.php?f=193&t=37399)<br>
This is a straight port of the full Debian Buster for ARM64 platforms, and is meant for development and testing rather than local gaming. However, it's also useful for running the Advance as a straight-up SBC, and can theoretically be configured as a (rather heavy) gaming station via APT packages, though the devs justifiably discourage it. In-place updating is provided by apt-get. Unfortunately, the author has not chosen to release his sources on GitHub, unlike most of the other projects available for the Odroid Go Advance.<br>
**Compatibility: Odroid Go Advance, Odroid Go Advance Black Edition**

# Discontinued Distributions<br>

## [Lakka](https://anonfiles.com/XdZ251eco2/Lakka-OdroidGoAdvance.arm-2.9-devel-20200304203338-e4d966e-odroidgo2_img/) ([Homepage](http://www.lakka.tv),[GitHub](https://github.com/libretro/Lakka-LibreELEC))
Lakka is another descendent of the ELEC family of OSes, made by the RetroArch team, and consists solely of RetroArch running on a Buildroot Linux base. As such, you'll be limited to libretro emulation cores. This has not proven to be a popular choice on the OGA, possibly because an official release has not yet been made, and possibly because EmuELEC, RetroRoller, and RRVL can boot directly to RetroArch and offer a similar experience to Lakka. As there has been no word from the devs on this build in a very long time, the OGA build of Lakka is considered discontinued. 

## [RetroRoller Legacy](https://mega.nz/#!e18xSRwQ!-MLRozykgSpnHiGkzuK21LSL5osTs8CqQPpsd6d9O-E) ([GitHub](https://github.com/valadaa48/retroroller_old))
The first couple of versions of RetroRoller were more of an add-on than a seperate build, and added RetroArch in the EmulationStation UI of either stock or The Retro Arena, allowing access to the more complex configurations available. It also includes manual commands for setting the CPU governor to maximum or controlled, and a functional sleep mode. Development has shifted to the new RetroRoller Arch and Void versions. 