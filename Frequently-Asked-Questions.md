**Main Controls**<br>
Sharpness adjustment : power + Up / Down<br>
Force joystick mode : power + B<br>
Brightness adjustment : power volume touch<br>
Change hardware scaling : power + A<br>
Take screenshot : power + X<br>
Force return to gmenu2x/reload gmenu2x : power + Select<br>
Reset : power + Start ( or reset button)<br>

**My SD card doesnt work!**<br>
Most MicroSD cards are formatted as exFAT by default, but OpenDingux on the RG-350 only supports the FAT32 and EXT file systems. A Windows utility for formatting an SD card as FAT32 can be found here: http://www.ridgecrop.demon.co.uk/guiformat.htm

**I plugged my RG-350 into my PC and nothing happened?**<br>
The RG-350 doesn't use Mass Storage mode when connected to a PC. There's a method to connect over USB but the simplest method for transferring files is to just use a MicroSD card.

**I heard you can do some cool stuff connected to the PC though!**<br>
You can, but you need to set up a [Network Driver](https://github.com/retrogamehandheld/RG-350/blob/master/drivers/windows/RG350-signed_driver.zip) in Windows first. After that, you can connect via USB, and then connect to the RG-350 over a network, via standard Linux/UNIX interfaces (SSH and SFTP). Explaining Linux is beyond the scope of this FAQ though, but it can be used to transfer files, among other things. 

**How do I install these OPK files?**<br>
OpenDingux has a package "management" system that's both simple and complex. All "installed" OPKs are stored in /media/data/apps on the device. To install an OPK, simply move it to this folder. To uninstall, delete it or move it out of this folder (I'd suggest moving it somewhere else in case you want to reinstall it again later). Unfortunately there's no way at this time to select an OPK file and have it automatically moved to the apps folder. 