# Preparation
In this guide you will have to edit VTF files. I would recommend you to use the software [VTFEdit](https://github.com/Wanty5883/Titanfall2/wiki/General-Info#tools) to open and extract them. To edit the textures, I personally use Photoshop and Paint.net.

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

To edit marvin screen chest, go to this location
> materials\models\robots\marvin

The file *`marvin_face_happy.vtf`* and / or *`marvin_face_sad`* can be replaced with any picture, their size have to be **128x128**.

[How to import texture in VTFEdit](https://github.com/Wanty5883/Titanfall2/wiki/Color-&-Texture-Info#4-import-texture-to-vtfedit)
# Repacking
[How to repack VPK files proprely ?](https://github.com/Wanty5883/Titanfall2/wiki/General-Info#how-to-repack-vpk-files-proprely-)

After following step by step the previous link

Rename pak000_000.vpk _to_ **client_mp_common.bsp.pak000_000.vpk**

Rename pak000_dir.vpk _to_ **englishclient_mp_common.bsp.pak000_dir.vpk**

Place both of the renamed files back into your game directory and then launch Titanfall 2. You should be able to see your new crosshair!

> Origin Games\Titanfall2\vpk\