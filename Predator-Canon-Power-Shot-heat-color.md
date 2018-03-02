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
For editing the Power Shot heat color, go to this directory:
> materials\models\fx

Open the file _`gatling_spin_glow.vmt`_ and find this string *`"$color2"    "[1 1 1]"`*

[Here](https://github.com/Wanty5883/Titanfall2/wiki/Color-&-Texture-Info#layercolor) more information about that value and how to edit the way you like.
## Example
[Here](https://gfycat.com/ShallowEasyAmericanrobin) is a little example.
# Repacking
[How to repack VPK files proprely ?](https://github.com/Wanty5883/Titanfall2/wiki/General-Info#how-to-repack-vpk-files-proprely-)

After following step by step the previous link

Rename pak000_000.vpk _to_ **client_mp_common.bsp.pak000_000.vpk**

Rename pak000_dir.vpk _to_ **englishclient_mp_common.bsp.pak000_dir.vpk**

Place both of the renamed files back into your game directory and then launch Titanfall 2. You should be able to see your new crosshair!

> Origin Games\Titanfall2\vpk\