# General info
Before getting into modding Titanfall 2, you should backup any VPK files that you will get into ([more info](https://github.com/Wanty5883/Titanfall2/wiki/General-Info#how-to-extract-vpks-properly-)), if you mess up or  your VPK files get corrupted, you don't need to download them via Origin because you have a backup! In this guide, the location of each VPK file will be listed at the beginning of a section.

This GitHub will be updated soon as I get new information about what’s possible around modding. You can check the [NoSkill Discord server](https://discord.gg/sEgmTKg) where I leave update notifications each time I add content.

The Discord server **is not a support server for vpk modding** (same for private message huh?). If you follow the guide correctly, everything should work. *However* talking about modding and asking for help / information are fine. Just read carefully before asking (correction are always welcome!)


## Tools
Here is a list of the third party software to use for modding Titanfall 2.

Titanfall files:
* Titanfall VPK Tool - [Download](https://dev.cra0kalo.com/?p=137)
* VPK renamer / move - [Info here](https://github.com/Wanty5883/Titanfall2/wiki/General-Info#vpk-renamer--move)
* Titanfall 2 weapon renamer - [Download](https://bitbucket.org/lunderdeamon/tf2renamer)

VTF & VMT
* VTFEdit - [Download](http://nemesis.thewavelength.net/index.php?p=41)
  * VTFVer - [Download](http://cra0kalo.com/public/VTFVer.zip) *not needed anymore, VTFEdit support v7.5*
* [VTF Shell](https://www.wunderboy.org/valve-hl2source-sdk-tools/#vtf_shell) - Recommended

Graphics / animation / color

* Paint.net - [Download](https://www.getpaint.net/)
  * [Gradient Mapping plug-in](https://forums.getpaint.net/topic/6265-gradient-mapping/)
  * [VTF plug-in](http://nemesis.thewavelength.net/index.php?p=50)
* Source VMT Color - [Download](https://dev.cra0kalo.com/?p=155)
* [RGB Tool converter](http://hewmc.blogspot.fr/2012/12/rgb-to-percentage-converter.html)
* [GIF splitter](https://ezgif.com/split)

3D Model
* Blender - [Download](https://www.blender.org/)
  * Blender Source Tool - [Download & info](https://developer.valvesoftware.com/wiki/Blender_Source_Tools)
* Crowbar - [Download & info](http://steamcommunity.com/groups/CrowbarTool)


## How to extract VPK's properly ?
When you are about to extract VPK files, you need a directory where files will be extracted from the selected VPK. This folder **should not** be inside your game directory. I would recommend you create a folder with an easy name like *`Titanfall 2 Modding`* in:
> C:\Users\YourSessionName\Documents

> C:\Users\YourSessionName\Documents\Titanfall 2 Modding

Once you have created this folder I would recommend to create a subfolder *`backup`* dedicated for, guess what... backups. (Yey!)

> C:\Users\YourSessionName\Documents\Titanfall 2 Modding\backup

Open the VPK Tool and press CTRL+O. Navigate to your game folder and open the right file (based on the guide you are reading). Once you loaded the VPK in the tool, click on the menu icon called *`Extract All`*. I personally put thoose files in a folder with the same name as the extracted VPK, way easier to manage when you extract files from different VPK's.

After the extraction is complete, open the folder where you extracted your files and delete the *`extracted_logs`* folder.

**Only open VPK files from the game directory. If you try to open VPK files from your backup folder, this will not work !**


## How to repack VPK files proprely ?
Open the Titanfall VPK Tool and you have to open the repacker tool, you have 2 way to do that, click on the *`Repack VPK`* icon, or go in *`Tools > Repacker`*. Once the tool opened, give as first directory your extracted folder
> e.g. C:\Users\YourSessionName\Documents\Titanfall_2_Modding\Extracted\englishclient_mp_common.bsp.pak000_dir.vpk

Then the second directory to give is your ouput, mean where repack file will go. I would recommend that to be simple
> C:\Users\YourSessionName\Documents\Titanfall 2 Modding\Repack\

Leave the VPK file name as is, and then click *`Build VPK`*. Once the PVK file have been built, navigate to their location. You will find two files named *`pak000_000.vpk`* *`pack000_dir.vpk`*.
Before moving thoose 2 files into your game directory, they have to be renamed. In each guide, you have to backup 2 files, their name have to be pasted on the 2 new files. You have to consider *`_dir`* in the name, that would indicate you which file get the right name. (Yeah I know, wreid. Let me show you an example !)

**e.g.**

Rename pak000_000.vpk *to* **client_mp_common.bsp.pak000_000.vpk**

Rename pak000_dir.vpk *to* **englishclient_mp_common.bsp.pak000_dir.vpk**


## VPK renamer / move
Bored of renaming / moving VPK files back to game directory ? There is a little batch script you can use !

```
ren "pak000_000.vpk" "client_mp_common.bsp.pak000_000.vpk"
ren "pak000_dir.vpk" "englishclient_mp_common.bsp.pak000_dir.vpk"
move "client_mp_common.bsp.pak000_000.vpk" "OriginGame\Titanfall2\vpk\client_mp_common.bsp.pak000_000.vpk"
move "englishclient_mp_common.bsp.pak000_dir.vpk" "OriginGame\Titanfall2\vpk\englishclient_mp_common.bsp.pak000_dir.vpk"
```
That's the script for *`englishclient_mp_common.bsp.pak000_dir.vpk`*, it can be adapted to any other VPK you edit quite often. **Don't forget to add correctly the game directory by replacing** *`OriginGame`* with e.g.
> C:\ProgramFile\Origin\Titanfall2\vpk\
## Notes