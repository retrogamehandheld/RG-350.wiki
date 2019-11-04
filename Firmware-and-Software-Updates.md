See [this video by Taki](https://www.youtube.com/watch?v=T0KrEOCp8gE) for a visual guide to updating firmware and software.

# RG-350_v1.5_BASE 231019 Firmware (STABLE RELEASE)

< Welcome to OpenDingux ! >
 -------------------------
        \   ^^
         \  (oo)___
            (__)\       )/\
                ----w |
                     ||

### Download here: 
https://drive.google.com/file/d/1Ae4ifght9KLp18v8uPCFFkLJJ85TlK8I/view?usp=sharing

### Mirror here:  
https://rs97.bitgala.xyz/RG-350/Latest%20Firmware/RG-350_BASE_v1.5_231019.img.7z

# Installation 
**PLEASE MAKE A BACKUP FIRST BEFORE YOU FLASH THIS**

1. Remove the internal sd card make sure you completely wipe it inc all the partitions 
2. Flash using your fav app system32 or etcher 
3. Then finally extend the ext4 partition with diskgenius or any other partition tool and your be good to go.

## Changelog v1.5_BASE 23/10/19
* New stable updates
* Linkdev (joystick drive) joins L2, R2, L3, R3
* Join hardware BGR switch
* Hardware stretching to bicubic algorithm
* Join the midi driver
* [!] Power + L1 switches to forced rocker mode, this mode is still in the trial phase, deadzone has not been completed, may not be very good
* Fixed SUSPEND regression (JBDoge comment)
* Replaced new fba with 180 rotation to play vertical games properly thanks to wanguangming..
* New picodrive v1.93 replaced fixes by tony-Jih
* New psx emulator pcsx4all_sauce_20191022 version.
* New emulator scummvm added.
* New emulator Vice c64 
* New app glutexo edit txt files
* New app ffplay video player
* New app gmu mp3 player

## KEY
* apps= aplications copy to /media/data/apps
* emulators= tested emulators copy to  /media/data/apps
* games= games that require no additional data copy to /media/data/apps
* ports= ports that require additional data in folders copy to /media/data/apps


## Required data files and locations for ports see below (note locations local or .local)

**Downloads here https://rs97.bitgala.xyz/RG-350/localpack/**

* bermudasyndrome.opk copy data to (local/home/.bermudasyndrome)
* cannonball.opk copy files to (local/home/.cannonball/roms)
* devilutionx-rg350.opk copy diabdat.mpq to (.local/share/diasurgical/devilution/diabdat.mpq)
* ecwolf.opk copy data file to (local/home/.ecwolf)
* eduke32.opk copy duke3d.grp to local/home/.eduke32
* hexen2.opk copy data1 to (local/home/.hexen2/data1)
* Quake-1.0-GCWZero-gles1.opk copy id1 to (.local/home/data/Quake/id1)
* REminiscence.opk copy data to (local/home/.REminiscence/data)
* shadow-warior.opk copy sw.grp to (local/home/.jfsw)
* Quake 3 Arena.opk pak files for Quake3 live under /usr/local/home/.q3a/baseq3/
* SDL Quake 2.opk **IF YOU HAVE PLAYED QUAKE2 BEFORE YOU NEED TO DELETE** .quake2/baseq2/config.cfg To add the full version Quake2-1.1-GCWZero-gles1.opk copy baseq2 to (.local/home/data/Quake2/baseq2) MUST BE LOWER CASE