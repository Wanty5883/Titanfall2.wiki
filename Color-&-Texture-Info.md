# Table of contents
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
***

## VTF
Here more information around VTF files. I'll refer to some header down bellow from guides.
### How to edit animated texture color
Once you loaded the texture in VTFEdit, extract it as PNG outside your extracted folder 
> e.g. C:\Users\YourSessionName\Documents\Titanfall 2 Modding\extracted texture

PNG format is important, for animated texture you need transparent background. 

To edit animated texture there is not a single way to do it, I'll show my way to do it but if you don't like it I'm pretty sure that you can find an other one on our friend Google, even like I did find by yourself how to !

1. __Load the picture into Photoshop__

Load the PNG file into Adobe Photoshop, should look like so. That background made of white and grey square mean that your background is transparent. That's very important ! If you don't [have same result](https://raw.githubusercontent.com/Wanty5883/Titanfall2/master/picture/Animated%20texture1.PNG) then you must doing something wrong (Do not use that picture from this link, right ?)

2. __Open gradient map__

![](https://github.com/Wanty5883/Titanfall2/blob/master/picture/Animated%20texture2.PNG?raw=true)

Once you loaded gradient map, it will add a layer and change the color of the texture. At this point you might get how this process make things easy about editing the color. To open gradient map tool click here

![](https://github.com/Wanty5883/Titanfall2/blob/master/picture/Animated%20texture3.PNG?raw=true)

![](https://github.com/Wanty5883/Titanfall2/blob/master/picture/Animated%20texture4.PNG?raw=true)

 * 1 is the opacity, but we don't really need it in that case
 * 2 is the color, that's the function are looking for

About my personnal preference, I would try to get close as possible of the original saturation. Here is something very similar to what [I use](https://github.com/Wanty5883/Titanfall2/blob/master/picture/Animated%20texture5.PNG?raw=true) IG. I let you play around with this tool, you will get used to it pretty easy.

3. __Save texture__

Once you have the color you want, export the texture as PNG (again very important) and make sure that you still have a transparent background. Do not make any other change to the texture such as size, compression, file format... etc

4. __Import texture to VTFEdit__

Import the edited texture in VTFEdit with the shortcut *`CTRL+I`* and load the texture. VTFEdit will ask to set some settings.
* General:
  * Normal Format - DXT1
  * Alpha Format - DXT5
  * Texture Type - Animated Texture
* Resize - uncheck it
* Mipmaps - check it
  * Mipmap Filter - Box
  * Sharpen Filter - Sharpen Soft
* Normal Map - uncheck it

Then *`OK`*. After processing you may see your edited texture finally loaded in VTFEdit, **it might look wreid** but if you done things correctly the game will read the texture correctly. Then just save the file and replace it in your VPK extracted folder where you are working on.
***
