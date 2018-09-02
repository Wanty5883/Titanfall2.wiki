# Preparation
In this guide you will have to edit vmt files. I would recommend you use the software [VTFEdit](https://github.com/Wanty5883/Titanfall2/wiki/General-Info#tools) to edit them. You can use text editor for that such as Atom, NotePad++, VIM and many other ones would work fine.

Navigate to your folder and find this VPK file:
> Origin Games\Titanfall2\vpk\

Copy these file and paste them in an empty folder somewhere else:
* englishclient_mp_common.bsp.pak000_dir.vpk
* client_mp_common.bsp.pak000_000.vpk

You will need the Titanfall VPK Tool, the program which will allow you to open and repack Titanfall VPK files. [Here](https://github.com/Wanty5883/Titanfall2/wiki/General-Info)
# Unpacking
Now that these files have been backed up and everything installed. Navigate to your game folder and open this file:
> Origin Games\Titanfall2\vpk\englishclient_mp_common.bsp.pak000_dir.vpk

[How to extract VPK's properly ?](https://github.com/Wanty5883/Titanfall2/wiki/General-Info#how-to-extract-vpks-properly-)
# Editing
To change pilot class models go to this directory:
> models\humans\pilots

To change the pilot class you want, first off find the file linked to this class. Then choose the class you want and duplicate them. Then just rename the duplicated files into the name of the class you wanted to change.

The files in the folder have different name who correspond to thoose pilot classes:
* pilot_jester = Stim
* pilot_medium_stalker = Holo
* pilot_medium_reaper = Pulse Blade
* pilot_medium_geist = Grapple
* pilot_heavy_roog = A-wall

The _f_ & _m_ at the end of the files are about female and male version of each pilot classes.

# Repacking
[How to repack VPK files proprely ?](https://github.com/Wanty5883/Titanfall2/wiki/General-Info#how-to-repack-vpk-files-proprely-)

After following step by step the previous link

Rename pak000_000.vpk _to_ **client_mp_common.bsp.pak000_000.vpk**

Rename pak000_dir.vpk _to_ **englishclient_mp_common.bsp.pak000_dir.vpk**

Place both of the renamed files back into your game directory and then launch Titanfall 2. You should be able to see your new crosshair!

> Origin Games\Titanfall2\vpk\