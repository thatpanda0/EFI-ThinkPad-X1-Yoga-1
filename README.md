# Hackintosh EFI Dump | Sequoia 15.7.3 on ThinkPad X1 Yoga-1st

### NOTE: You WILL need a USB drive with ~32GB storage, AND a second computer (with internet) to fix WiFi issues. WiFi does NOT work out of the box.

---
This repo should contain all EFI (using OpenCore 1.0.6) for booting macOS.  
It should take more or less than 40-60 seconds to boot (looking into this issue) and has support for most things:

## Working

- CPU, iGPU, RAM
    * Using i5-6300U @ 2.4 GHz
    * Intel HD Graphics 520, spoofed as UHD Graphics 620
    * 8 (2x4)GB LPDDR3 1867 MHz RAM
- Displays
    * No HiDPI support, 2560x1440 @ 60Hz LED
- Keyboard
    * Win maps to CMD, Alt maps to OPTION
- Touchpad, TrackPoint (low sensitivity)
    * Zooming out with 2 fingers does NOT work on Touchpad
- *MOST* ports
- Bluetooth (with AirportItlwm spoof)
- WiFi (with AirportItlwm spoof)
    * As Intel Dual Band Wireless-AC 8260
- Audio
    * Boot chime! Enable manually by turning ``StartupMute`` to 00 in config.plist
    * As HD Audio, Conexant CX11852
- Touchscreen, Stylus
    * ThinkPad Pen Pro has button support sometimes
- Sleep (see ``sleep.md``)

## Not tested

- Ports (not tested): Mini DisplayPort, SD card slot

## Does not work

- Fingerprint reader
- Continuity features/AirDrop (AirportItlwm and hardware limitation)
- Battery management
     * Re-enable SMCBatteryManager, ECEnabler.kext in config.plist manually


## My WiFi doesn't work

~~Womp womp just use ```itlwm``` instead of ```AirportItlwm```~~ (viable but HeliPort is not included here see https://openintelwireless.github.io/HeliPort/)

See guide: https://github.com/randomappleboi/Native-Wifi-for-Hackintoshes-with-Intel-Wireless-cards-on-macOS-sequoia

Alternatively, check usage.md in the Post-Install Patching > WiFi and Bluetooth section.
