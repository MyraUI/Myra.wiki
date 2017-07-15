### Overview
This guide will demonstrate how to load a custom UI stylesheet. That process is rather complicated, because such stylesheet consists of following essential components: stylesheet file, texture atlas file, underlying image file and fonts(every one consisting from font desription file and underlying image).
In this guide we'll have one underlying image, containing both UI and font glyphs:
![](https://raw.githubusercontent.com/rds1983/Myra/master/Source/Samples/Myra.Samples.CustomUIStylesheetSample/Content/ui_stylesheet_image.png)

That is common practice and good solution performance-wise. As the renderer wouldn't need to switch beetween textures when drawing the UI.

### Content
We're going to import content through the MG's Content Pipeline. Please, take a look how it is organized:
![https://github.com/rds1983/Myra/tree/master/Source/Samples/Myra.Samples.CustomUIStylesheetSample/Content](https://github.com/rds1983/Myra/tree/master/Source/Samples/Myra.Samples.CustomUIStylesheetSample/Content)


is following:
```c#
private readonly AssetManager _assetManager = new AssetManager(new ResourceAssetResolver(typeof(CustomUIStylesheetSample).GetTypeInfo().Assembly, "Myra.Samples.Resources."));
```

Our main concern is to make sure complex assets(ones that reference others) have correct references.
Take a look at resources to see how things are organized: [https://github.com/rds1983/Myra/tree/master/Source/Myra.Samples/Resources](https://github.com/rds1983/Myra/tree/master/Source/Myra.Samples/Resources)

Underlying image had been demonstrated in the previous chapter.

It is being used by the [uiskin.atlas](https://github.com/rds1983/Myra/blob/master/Source/Myra.Samples/Resources/uiskin.atlas). Notice that it doesnt reference uiskin.png directly, but through wrapper [uiskin.png.json](https://github.com/rds1983/Myra/blob/master/Source/Myra.Samples/Resources/uiskin.png.json).
That wrapper tells Texture2DLoader to premultiply alpha after the texture is loaded.

Now take a look at the [default.fnt](https://github.com/rds1983/Myra/blob/master/Source/Myra.Samples/Resources/default.fnt). It has following string:
```
page id=0 file="uiskin.atlas:default"
```
As it had been said in the previous chapter, our font glyphs are stored on same texture as UI elements. Thefore in that string we tell BitmapFontLoader to use Sprite with id 'default' on SpriteSheet with id 'uiskin.atlas' as the font underlying image.

Finally take a look at the actualy JSON stylesheet file: [uiskin.json](https://github.com/rds1983/Myra/blob/master/Source/Myra.Samples/Resources/uiskin.json).
Notice how it references other assets:
```json
    "fonts": {
        "default-font": "default.fnt"
    },
    "spriteSheet": "uiskin.atlas",
```
Probably everything there is understandable without any explanation.

### Loading UI Stylesheet and setting it as default
If we have all asset references organized correctly, then loading of the UI stylesheet and setting it as default is quite easy:
```c#
// Load UI style sheet
var stylesheet = _assetManager.Load<Stylesheet>("uiskin.json");
				
// Set new style sheet as default
DefaultAssets.UIStylesheet = stylesheet;
```

It's important to notice that new style will be applied only to widgets created after the execution of above code.
Therefore it's best to place the stylesheet loading before the actual game starts(i.e. at LoadContent).

### Sample
Complete sample is available here: https://github.com/rds1983/Myra/blob/master/Source/Myra.Samples/CustomUIStylesheetSample.cs

It produces following result:
![](https://raw.githubusercontent.com/rds1983/Myra/master/Screenshots/CustomUIStylesheetSample.png)