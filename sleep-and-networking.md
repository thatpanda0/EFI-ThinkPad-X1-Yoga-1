# Sleep

## Patches
For this we will basically be following the Dortania guide, if you prefer to read that see https://dortania.github.io/OpenCore-Post-Install/universal/sleep.html#preparations. Once macOS is fully installed, run
```zsh
sudo pmset autopoweroff 0
sudo pmset powernap 0
sudo pmset standby 0
sudo pmset proximitywake 0
sudo pmset tcpkeepalive 0
```
in Terminal. 

Check that your boot arguments include
```
igfxonln=1 swd_panic=1 keepsyms=1
```
Check that Wake on Lan **and** USB Power on Sleep in BIOS are set to "off". 

As a final check, run ``pmset -g`` in Terminal. Your command should look something like 
```zsh
user@Users-MBP ~ % pmset -g
System-wide power settings:
 SleepDisabled		0
Currently in use:
 lidwake              1
 Sleep On Power Button 1
 autopoweroff         0
 standbydelayhigh     86400
 autopoweroffdelay    259200
 lowpowermode         0
 proximitywake        0
 standby              0
 standbydelaylow      10800
 ttyskeepawake        1
 hibernatemode        0
 powernap             0
 gpuswitch            2
 hibernatefile        /var/vm/sleepimage
 highstandbythreshold 50
 displaysleep         15
 womp                 0
 networkoversleep     0
 sleep                30
 tcpkeepalive         0
 halfdim              1
 disksleep            10
```

## WiFi and Bluetooth status

For the current branch using spoofing as Broadcom cards, WiFi and Bluetooth should work fine. There are some issues with WiFi occasionally dropping, but they occur mostly at random and I may look into them. 

However, for the branch using laobamac/itlwm, **WiFi and Bluetooth are completely fried**. They will deterministically fail upon waking up from sleep, and Bluetooth fails frequently for no reason. I currently have the patch

```
-btlfxallowanyaddr -btlfxboardid msgbuf=1048576
```

set in boot-args along with the standard ones, which helps Bluetooth issues a bit. Generally, however, do NOT use the branch with laobamac/itlwm, it is very unstable. 
I have replaced IntelBluetoothFirmware and other Bluetooth kexts with IntelBTUnified.kext from (https://github.com/macintelk/IntelBTUnified/). It currently appears to work but is extremely questionable and I 100% would not use this as a daily driver.

Update (12/11/2026): I have not had many issues with Bluetooth with IntelBTUnified, though it does randomly disconnect. Using ``sudo pkill bluetoothd`` fixed it so it may be a one-off but I will be monitoring


## Fix history (ignore unless curious)

Initially I believed that sleep was broken due to some kext being wrong, so I disabled Sinetek-rtsx.kext since I don't use the microSD card reader anyways. However, that was not the fix. 

I then used Hackintool to disable ports ``HS02, HS05, HS11, HS12, SS02, SS04, S05`` which were ports that were either imaginary or not used, and reduced my port count from 18 to 11. 

The two fixes above worked temporarily, but I eventually entered a cycle where the laptop would sleep in S3 for 8 seconds and then immediately go to DarkWake for 46 seconds, effectively never sleeping, due to some "IGBE". 

To resolve this I just wrote a patch for the _PRW by using MaciASL to change 0x04 to 0x00 in config.plist:
```xml
<dict>
	<key>Base</key>
	<string></string>
	<key>BaseSkip</key>
	<integer>0</integer>
	<key>Comment</key>
	<string>_PRW (0x6D, 0x04) to (0x6D, 0x00) (IGBE/XHCI)</string>
	<key>Count</key>
	<integer>0</integer>
	<key>Enabled</key>
	<true/>
	<key>Find</key>
	<data>EgYCCm0KBA==</data>
	<key>Limit</key>
	<integer>0</integer>
	<key>Mask</key>
	<data></data>
	<key>OemTableId</key>
	<data></data>
	<key>Replace</key>
	<data>EgYCCm0KAA==</data>
	<key>ReplaceMask</key>
	<data></data>
	<key>Skip</key>
	<integer>0</integer>
	<key>TableLength</key>
	<integer>0</integer>
	<key>TableSignature</key>
	<data>RFNEVA==</data>
</dict>
```

This seems to have worked as reflected by Terminal:

```zsh
user@Users-MBP ~ % pmset -g log | grep -e "Sleep.*due to" -e "Wake.*due to" | tail -n 30
2026-11-27 19:33:28 -0800 Sleep               	Entering Sleep state due to 'Software Sleep pid=168':TCPKeepAlive=disabled Using AC (Charge:0%) 769 secs  
2026-11-27 19:46:17 -0800 Wake                	Wake from Normal Sleep [CDNVA] : due to power-button/User Using AC (Charge:0%) 5137 secs 
2026-11-27 21:11:54 -0800 Sleep               	Entering Sleep state due to 'Software Sleep pid=168':TCPKeepAlive=disabled Using AC (Charge:0%) 541 secs  
2026-11-27 21:20:55 -0800 Wake                	Wake from Normal Sleep [CDNVA] : due to power-button/User Using AC (Charge:0%) 416 secs  
2026-11-27 21:27:51 -0800 Sleep               	Entering Sleep state due to 'Software Sleep pid=168':TCPKeepAlive=disabled Using AC (Charge:0%) 2473 secs 
2026-11-27 22:09:04 -0800 Wake                	Wake from Normal Sleep [CDNVA] : due to power-button/User Using AC (Charge:0%)           
2026-11-28 00:32:21 -0800 Sleep               	Entering Sleep state due to 'Software Sleep pid=168':TCPKeepAlive=disabled Using AC (Charge:0%) 7248 secs 
2026-11-28 02:33:09 -0800 DarkWake            	DarkWake from Normal Sleep [CDN] : due to RTC/Maintenance Using AC (Charge:0%) 47 secs   
2026-11-28 02:33:56 -0800 Sleep               	Entering Sleep state due to 'Maintenance Sleep':TCPKeepAlive=disabled Using AC (Charge:0%) 2190 secs 
2026-11-28 03:10:26 -0800 DarkWake            	DarkWake from Normal Sleep [CDN] : due to RTC/Maintenance Using AC (Charge:0%) 45 secs   
2026-11-28 03:11:11 -0800 Sleep               	Entering Sleep state due to 'Maintenance Sleep':TCPKeepAlive=disabled Using AC (Charge:0%) 1379 secs 
2026-11-28 03:34:10 -0800 DarkWake            	DarkWake from Normal Sleep [CDN] : due to RTC/Maintenance Using AC (Charge:0%) 46 secs   
2026-11-28 03:34:56 -0800 Sleep               	Entering Sleep state due to 'Maintenance Sleep':TCPKeepAlive=disabled Using AC (Charge:0%) 3614 secs 
2026-11-28 04:35:10 -0800 DarkWake            	DarkWake from Normal Sleep [CDN] : due to RTC/Maintenance Using AC (Charge:0%) 46 secs   
2026-11-28 04:35:56 -0800 Sleep               	Entering Sleep state due to 'Maintenance Sleep':TCPKeepAlive=disabled Using AC (Charge:0%) 3614 secs 
2026-11-28 05:36:10 -0800 DarkWake            	DarkWake from Normal Sleep [CDN] : due to RTC/Maintenance Using AC (Charge:0%) 46 secs   
2026-11-28 05:36:56 -0800 Sleep               	Entering Sleep state due to 'Maintenance Sleep':TCPKeepAlive=disabled Using AC (Charge:0%) 3614 secs 
2026-11-28 06:37:10 -0800 DarkWake            	DarkWake from Normal Sleep [CDN] : due to RTC/Maintenance Using AC (Charge:0%) 46 secs   
2026-11-28 06:37:56 -0800 Sleep               	Entering Sleep state due to 'Maintenance Sleep':TCPKeepAlive=disabled Using AC (Charge:0%) 3614 secs 
2026-11-28 07:38:10 -0800 DarkWake            	DarkWake from Normal Sleep [CDN] : due to RTC/Maintenance Using AC (Charge:0%) 46 secs   
2026-11-28 07:38:56 -0800 Sleep               	Entering Sleep state due to 'Maintenance Sleep':TCPKeepAlive=disabled Using AC (Charge:0%) 3614 secs 
2026-11-28 08:39:10 -0800 DarkWake            	DarkWake from Normal Sleep [CDN] : due to RTC/Maintenance Using AC (Charge:0%) 46 secs   
2026-11-28 08:39:56 -0800 Sleep               	Entering Sleep state due to 'Maintenance Sleep':TCPKeepAlive=disabled Using AC (Charge:0%) 3614 secs 
2026-11-28 09:40:10 -0800 DarkWake            	DarkWake from Normal Sleep [CDN] : due to RTC/Maintenance Using AC (Charge:0%) 45 secs   
2026-11-28 09:40:55 -0800 Sleep               	Entering Sleep state due to 'Maintenance Sleep':TCPKeepAlive=disabled Using AC (Charge:0%) 245 secs  
2026-11-28 09:45:00 -0800 Wake                	Wake from Normal Sleep [CDNVA] : due to power-button/User Using AC (Charge:0%) 9739 secs 
2026-11-28 12:27:19 -0800 Sleep               	Entering Sleep state due to 'Idle Sleep':TCPKeepAlive=disabled Using AC (Charge:0%) 3609 secs 
2026-11-28 13:27:28 -0800 Wake                	Wake from Normal Sleep [CDNVA] : due to power-button/User Using AC (Charge:0%)           
2026-11-28 17:47:37 -0800 Sleep               	Entering Sleep state due to 'Idle Sleep':TCPKeepAlive=disabled Using AC (Charge:0%) 4590 secs 
2026-11-28 19:04:07 -0800 Wake                	Wake from Normal Sleep [CDNVA] : due to power-button/User Using AC (Charge:0%)     
```
