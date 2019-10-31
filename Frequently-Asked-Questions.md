**My SD card doesnt work!**<br>
Most MicroSD cards are formatted as exFAT by default, but OpenDingux on the RG-350 only supports the FAT32 and EXT file systems. A Windows utility for formatting an SD card as FAT32 can be found here: http://www.ridgecrop.demon.co.uk/guiformat.htm

**I plugged my RG-350 into my PC and nothing happened?**<br>
The RG-350 doesn't use Mass Storage mode when connected to a PC. There's a method to connect over USB but the simplest method for transferring files is to just use a MicroSD card.

**I heard you can do some cool stuff connected to the PC though!**<br>
Then head on over to [this Wiki page](https://github.com/retrogamehandheld/RG-350/wiki/Connecting-to-your-PC) and follow the instructions listed.

**How do I install these OPK files?**<br>
OpenDingux has a package "management" system that's both simple and complex. All "installed" OPKs are stored in /media/data/apps on the device. To install an OPK, simply move it to this folder. To uninstall, delete it or move it out of this folder (I'd suggest moving it somewhere else in case you want to reinstall it again later). Unfortunately there's no way at this time to select an OPK file and have it automatically moved to the apps folder, but it's easy enough to copy off of the SD card to /media/data/apps.