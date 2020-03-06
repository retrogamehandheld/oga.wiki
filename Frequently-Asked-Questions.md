## Where can I buy this device?<br>
Check out our [Where to Buy](https://github.com/retrogamehandheld/oga/wiki/Where-to-buy) page.  Be aware that demand is currently high and supply is very low. Be patient. 

## I don't see an AliExpress link!<br>
That's correct, HardKernel, the makers of the Odroid Go Advance, are a South Korean company. Don't expect an AliExpress store with the usual cheap shipping. 

## How hard is it to assemble?<br>
It's not difficult, and HardKernel has [YouTube videos of the assembly process](https://youtu.be/im46rlz0Nwg), but some retailers (such as Ameridroid) will pre-assemble it for you. 

## What OS does it come with?<br>
It doesn't. There are a number of ["Custom firmwares"](https://github.com/retrogamehandheld/oga/wiki/Custom-Firmwares), which are actually operating system builds that get installed to SD card. In addition to the OS image provided by HardKernel for download, a number of developers are working on their own alternatives to serve different niches. 

## What are the hotkeys?<br>
It differs with each OS build. Check [this Wiki page](https://github.com/retrogamehandheld/oga/wiki/Hotkey-Combos) for more info. 

## What WiFi adapters work?<br>
Any Linux compatible adapter should work if drivers are provided. The HardKernel-provided OS image includes support for a number of WiFI chipsets. The following devices have been confirmed to work:<br>

* [Edimax EW-7611ULB](https://www.amazon.com/gp/product/B01KVZB3A4/)
* [ODROID WiFi Module 0](https://ameridroid.com/products/wifi-module-0)
* [ODROID WiFi Module 5a](https://ameridroid.com/products/wifi-module-5a)
* [AmeriDroid WiFi Module 5](https://ameridroid.com/products/wifi-module-5)
* [TP-Link TL-WN725N](https://www.amazon.com/TP-Link-wireless-network-Adapter-SoftAP/dp/B008IFXQFU/)
* [Goliton RT3070](https://www.amazon.com/Goliton-Wireless-Network-Transmitter-Receiver/dp/B016I6DJ5C/)

## What's the root password?<br>
Depends on what OS you're running:<br>
* Stock: Logon with odroid/odroid and use sudo
* The RetroArena: Logon with odroid/odroid and use sudo
* EmuELEC: root/emuelec
* Batocera: root/Linux
* Debian Buster: root/odroid

## Where do the BIOS files go?<br>
Also depends on which OS you're using.<br>
### Stock:<br>
List courtesy of Crash Override via schpreck<br>
* Atari Lynx - requires lynxboot.img BIOS in /opt/libretro/handy
* SegaCD - requires bios_CD_U.bin BIOS in /opt/libretro/genesis-plus-gx
* TurboGrafx 16 CD - requires syscard3.pce BIOS in /opt/libretro/beetle-pce-fast
* PlayStation - optional BIOS in /opt/libretro/pcsx_rearmed<br>

### TheRA:<br>
The Retro Arena build is based off of stock, and uses the same four locations above. 

### EmuELEC: <br>
All BIOS files go in /storage/roms/bios (or /roms/bios via SMB).