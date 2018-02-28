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
This color values are not *hex*, *RGB* or *HSL*. Here the value [1 1 1] is pure white, [0 0 0] is pure black. Based on that other color can be set. With math you can obtain precise color, but well good luck with that ! I use the [SourceVMTColor](https://github.com/Wanty5883/Titanfall2/wiki/General-Info#tools) tool which make things lot easier. Very easy to use.