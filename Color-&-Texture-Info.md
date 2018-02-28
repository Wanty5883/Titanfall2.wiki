# VMT & VTF
VMT and VTF files are working together. VTF are the one who contain textures (graphics) sets and VMT are the one who content the materials (values).
## VMT
Here more information around VMT files. I'll refer to some header down bellow from guides.
### $layercolor
This parameter is the one who set color for some texture, that to mention isn't the case everytimes. Color can be set by an external VTF file.
This is the kind of value you might encounter in Titanfall VMT files.
```
$layercolor2      "[3 0 3]"
```
_`$layercolor2`_ use rgb values but not 0 – 255. When you use brackets, Source interprets the values contained in the brackets as rgb in %. If you are not familiar with rgb values I recommend you take a look at [SourceVMTColor](https://github.com/Wanty5883/Titanfall2/wiki/General-Info#tools), this tool make things lot easier. If you are familiar with rgb values 255 become 1 and 0 still 0. For example this pink [255 0 255] become [1 0 1] in percent. [1 1 1] is pure white and [0 0 0] black.

You can get more brightness using value up than 1. For heat color I would recommend to use value between 1 and 5. More is too much in game (personnal preference).