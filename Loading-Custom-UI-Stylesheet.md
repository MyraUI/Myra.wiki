### Overview
This guide will demonstrate how to load a custom UI stylesheet.
That process is rather complicated, because such stylesheet consists of following essential components: stylesheet file, spritesheet file, underlying image file and fonts(every one consisting from font desription file and underlying image).
In this guide we'll have one underlying image, containing both UI and font glyphs:
![](https://raw.githubusercontent.com/rds1983/Myra/master/Myra.Samples/Resources/uiskin.png)

That is common practice and good solution performance-wise. As the renderer wouldn't need to switch beetween textures when drawing the UI.

### File Storage
We are going to store our resources as ordinary .NET resources:
https://github.com/rds1983/Myra/tree/master/Myra.Samples/Resources
Every file
