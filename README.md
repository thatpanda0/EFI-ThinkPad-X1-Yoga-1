# Hackintosh EFI Dump | Sequoia 15.7.3 on ThinkPad X1 Yoga 1

This repo should contain all EFI files (using OpenCore 1.0.6) for booting macOS, and WiFi is now integrated!
It should take ~40-60 seconds to bootand has support for most hardware:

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
- Bluetooth (IntelBTUnified.kext)
- WiFi (laobamac/Airportitlwm)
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


