### Overview
This guide will demonstrate how to load a custom UI stylesheet. That process is rather complicated, because such stylesheet consists of following essential components: stylesheet file, texture atlas file, underlying image file and fonts(every one consisting from font desription file and underlying image).
In this guide we'll have one underlying image, containing both UI and font glyphs:
![](https://raw.githubusercontent.com/rds1983/Myra/master/Source/Samples/Myra.Samples.CustomUIStylesheetSample/Content/ui_stylesheet_image.png)

That is common practice and good solution performance-wise. As the renderer wouldn't need to switch beetween textures when drawing the UI.

### Content
We're going to import content through the MG's Content Pipeline. Please, take a look how it is organized:
[https://github.com/rds1983/Myra/tree/master/Source/Samples/Myra.Samples.CustomUIStylesheetSample/Content](https://github.com/rds1983/Myra/tree/master/Source/Samples/Myra.Samples.CustomUIStylesheetSample/Content)

It consists of underlying image ui_stylesheet_image.png(shown above), ui_font.fnt(font in BMFont ASCII format), ui_stylesheet_atlas.atlas(LibGDX format) and ui_stylesheet.json(UI skin itself).

Now, if you take a look at Content.mgcb, you'll notice that default MonoGame.Extended importers/processors for TextureAtlas and BitmapFonts arent used (MonoGame.Extended.Content.Pipeline.dll is not even referenced), but corresponding importers/processors of Myra are used instead.

Such approach is used because standard MGE stuff doesnt have required functionality: TextureAtlas importer lacks ability to import nine patch regions and you can't tell BitmapFont importer that backing image is a texture region in the atlas.
Both issues are fixed in Myra's importers: [ui_stylesheet_atlas.atlas](https://github.com/rds1983/Myra/blob/master/Source/Samples/Myra.Samples.CustomUIStylesheetSample/Content/ui_stylesheet_atlas.atlas) contains nine patch regions(ones with 'split:' fields). And [ui_font.fnt](https://github.com/rds1983/Myra/blob/master/Source/Samples/Myra.Samples.CustomUIStylesheetSample/Content/ui_font.fnt) is told to use "ui_stylesheet_atlas:default" as backing image (texture region 'default' at atlas 'ui_stylesheet_atlas'.

Finally take a look at the actualy JSON stylesheet file: [uiskin.json](https://github.com/rds1983/Myra/blob/master/Source/Myra.Samples/Resources/uiskin.json).
Notice how it references other assets:
```json
    "textureAtlas": "ui_stylesheet_atlas",
    "textBlock": {
        "font": "ui_font"
...
```
Probably everything there is understandable without any explanation.

### Loading UI Stylesheet and setting it as default
If we have everything organized correctly, then loading of the UI stylesheet and setting it as default is quite easy:
```c#
// Load UI style sheet
_stylesheet = Content.Load<Stylesheet>("ui_stylesheet");
Stylesheet.Current = _stylesheet;
```
It's important to notice that new style will be applied only to widgets created after the execution of above code.
Therefore it's best to place the stylesheet loading before the actual game starts(i.e. at LoadContent).

### Sample
Complete sample is available here:
[https://github.com/rds1983/Myra/tree/master/Source/Samples/Myra.Samples.CustomUIStylesheetSample](https://github.com/rds1983/Myra/tree/master/Source/Samples/Myra.Samples.CustomUIStylesheetSample)

It produces following result:
![](https://raw.githubusercontent.com/rds1983/Myra/master/Screenshots/CustomUIStylesheetSample.png)