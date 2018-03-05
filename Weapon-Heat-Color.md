# Table of contents
* [Preparation](https://github.com/Wanty5883/Titanfall2/wiki/Weapon-Heat-Color#preparation)
* [Unpacking](https://github.com/Wanty5883/Titanfall2/wiki/Weapon-Heat-Color#unpacking)
* [Editing](https://github.com/Wanty5883/Titanfall2/wiki/Weapon-Heat-Color#editing)
  * [LSTAR](https://github.com/Wanty5883/Titanfall2/wiki/Weapon-Heat-Color#lstar)
  * [Charge Rifle](https://github.com/Wanty5883/Titanfall2/wiki/Weapon-Heat-Color#charge-rifle)
  * [Northstar Railgun](https://github.com/Wanty5883/Titanfall2/wiki/Weapon-Heat-Color#northstar-railgun)
* [Repacking](https://github.com/Wanty5883/Titanfall2/wiki/Weapon-Heat-Color#repacking)
# Preparation
In this guide you will have to edit vmt files. I would recommend you to use the software [VTFEdit](https://github.com/Wanty5883/Titanfall2/wiki/General-Info#tools) to edit them. You can use text editor for that such as Atom, NotePad++, VIM and many other ones would work fine.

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
To edit the following weapon heat colors you need to find their .vmt files. Using VTFEdit or your text editor find the line _`$layercolor2`_. Further in this guide you will find the different file locations and details about what modifications can be done.

[Here](https://github.com/Wanty5883/Titanfall2/wiki/Color-&-Texture-Info#layercolor) more information about that value and how to edit the way you like.
## LSTAR
For editing lstar heat color, go to this location
> \materials\models\weapons\lstar

Open the file *`lstar_heat_charge.vmt`* and find the line _`$layercolor2`_.

You can change this value to any color.
### LSTAR example
I made a little video that show off different heat color [here](https://www.youtube.com/watch?v=XskIpdwQg9s)
## Charge Rifle
For editing charge rifle, go to this location
> \materials\models\weapons\defender

Open the file _`defender_charge.vmt`_ and find the line _`$layercolor2`_.

You can change this value to any color.
### Charge Rifle example
[Here](https://gfycat.com/SomberUnrulyCricket) little example.
## Northstar Railgun
For editing Northstar railgun, go to both this location.

> \materials\models\weapons\titan_sniper_rifle

> \materials\models\weapons_r2\titan_plasma_railgun

Open the files _`titan_sniper_rifle_fx.vmt`_ and ``titan_sniper_charge_fx.vmt``  and find the line _`$layercolor2`_

You can change this value to any color.
### Northstar Railgun example
[Here](https://gfycat.com/UnlawfulCompetentFairybluebird) a little example
# Repacking
[How to repack VPK files proprely ?](https://github.com/Wanty5883/Titanfall2/wiki/General-Info#how-to-repack-vpk-files-proprely-)

After following step by step the previous link

Rename pak000_000.vpk _to_ **client_mp_common.bsp.pak000_000.vpk**

Rename pak000_dir.vpk _to_ **englishclient_mp_common.bsp.pak000_dir.vpk**

Place both of the renamed files back into your game directory and then launch Titanfall 2. You should be able to see your new crosshair!

> Origin Games\Titanfall2\vpk\