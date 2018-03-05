# Table of contents
* [Preparation](https://github.com/Wanty5883/Titanfall2/wiki/Network-information-color#preparation)
* [Unpacking](https://github.com/Wanty5883/Titanfall2/wiki/Network-information-color#unpacking)
* [Editing](https://github.com/Wanty5883/Titanfall2/wiki/Network-information-color#editing)
  * [Creator name color](https://github.com/Wanty5883/Titanfall2/wiki/Network-information-color#creator-name-color)
* [Repacking](https://github.com/Wanty5883/Titanfall2/wiki/Network-information-color#repacking)
# Preparation
In this guide you will have to edit res files. You can use text editor for that such as Atom, NotePad++, VIM and many other ones would work fine.

Navigate to your folder and find this VPK file:
> Origin Games\Titanfall2\vpk\

Copy these file and paste them in an empty folder somewhere else:
* englishclient_frontend.bsp.pak000_dir.vpk
* client_frontend.bsp.pak000_000.vpk

You will need the Titanfall VPK Tool, the program which will allow you to open and repack Titanfall VPK files. [Here](https://github.com/Wanty5883/Titanfall2/wiki/General-Info)
# Unpacking
Now that these files have been backed up and everything installed. Navigate to your game folder and open this file:
> Origin Games\Titanfall2\vpk\englishclient_frontend.bsp.pak000_dir.vpk

[How to extract VPK's properly ?](https://github.com/Wanty5883/Titanfall2/wiki/General-Info#how-to-extract-vpks-properly-)
# Editing
To edit the Network menu interface text color, go to this location
>resource\ui\menus\panels

Open the file *`community_info.res`*
## Creator name color
In the file *`community_info.res`* find for the following code block
```
	CreatorName
	{
		ControlName				Label
		pin_to_sibling			CreatorLabel
		pin_corner_to_sibling	TOP_LEFT
		pin_to_sibling_corner	TOP_RIGHT
		wide					600
		tall					30
		visible					1
		font 					Default_28
		fgcolor_override		"87 151 219 128"
	}
```
You can edit this string *`fgcolor_override  "87 151 219 128"`*. The 3 first value are RGB and the 4th one is the opacity. I would recommend to keep 128.
# Repacking
[How to repack VPK files proprely ?](https://github.com/Wanty5883/Titanfall2/wiki/General-Info#how-to-repack-vpk-files-proprely-)

After following step by step the previous link

Rename pak000_000.vpk _to_ **client_frontend.bsp.pak000_000.vpk**

Rename pak000_dir.vpk _to_ **englishclient_frontend.bsp.pak000_dir.vpk**

Place both of the renamed files back into your game directory and then launch Titanfall 2. You should be able to see your new crosshair!

> Origin Games\Titanfall2\vpk\