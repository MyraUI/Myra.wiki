### Overview
Myra has its own system of the asset management which - unlike MonoGame Content Pipeline - loads raw assets.

### Assets Storage
First of all you would need to choose way of the assets storage. There are 2 common choices:
1. Store as ordinary files. You would need to keep fresh copies of the asset files in the game output folder in that case. The easy solution is to add asset files to the game project with "Build Action" set to "None" and "Copy to Output Directory" set to "Copy if newer". Though sometimes you would need to rebuild the whole project for files to be copied.
2. Store as embedded resources. Again you would need to add asset files to the project. But "Build Action" had to be "Embedded Resource" and "Copy to Output Directory" - "None" in that case.

### Creating AssetManager
Now to access assets you would need to create the [AssetManager](https://github.com/rds1983/Myra/blob/master/src/Myra/Assets/AssetManager.cs).
AssetManager's constructor has only one parameter of type [IAssetResolver](https://github.com/rds1983/Myra/blob/master/src/Myra/Assets/IAssetResolver.cs).
IAssetResolver's purpose is to open a Stream for the specified assetName(i.e. 'texture.png').
If you had chosen first variant of the assets storage(file system) then [FileAssetResolver](https://github.com/rds1983/Myra/blob/master/src/Myra/Assets/FileAssetResolver.cs) should be used.
And the AssetManager creation code would be(assuming that the asset files are stored in folder 'Assets'):
```c#
AssetManager assetManager = new AssetManager(new FileAssetResolver("Assets"));
```
Or if you had chosen second variant(resources) then [ResourceAssetResolver](https://github.com/rds1983/Myra/blob/master/src/Myra/Assets/ResourceAssetResolver.cs) should be used. And AssetManager creation code would look like following:
```c#
AssetManager assetManager = new AssetManager(new ResourceAssetResolver(myAssembly, "Resources"));
```

### Loading Assets
Loading assets is done similar to the way provided by MonoGame's Content Pipeline.
I.e. following code loads Texture2D from asset 'texture.png':
```c#
Texture2D texture = assetManager.Load<Texture2D>("texture.png");
```
Or this code loads SpriteFont from asset 'myFont.fnt':
```c#
BitmapFont font = assetManager.Load<SpriteFont>("myFont.fnt");
```

Every asset type is associated with it's own AssetLoader. Following AssetLoaders are available out of the box:

Type|AssetLoader Type|Description
----|----------------|-----------
Texture2D|[Texture2DLoader](https://github.com/rds1983/AbarimEngine/blob/master/Source/AbarimEngine/Assets/Texture2DLoader.cs)|Texture in BMP, TGA, PNG, JPG, GIF or PSD format. Alpha is being premultiplied after the loading.
[SpriteFont](https://github.com/rds1983/AbarimEngine/blob/master/Source/AbarimEngine/Assets/BitmapFontLoader.cs)|[SpriteFontLoader](https://github.com/rds1983/AbarimEngine/blob/master/Source/AbarimEngine/Assets/BitmapFontLoader.cs)|Font in AngelCode's BMFont ASCII .fnt format
[TextureAtlas](https://github.com/craftworkgames/MonoGame.Extended/blob/develop/Source/MonoGame.Extended/TextureAtlases/TextureAtlas.cs)|[TextureAtlasLoader](https://github.com/rds1983/AbarimEngine/blob/master/Source/AbarimEngine/Assets/TextureAtlasLoader.cs)|TextureAtlas in LibGDX .atlas format.
[Project](Source/AbarimEngine/Graphics2D/UI/Project.cs)|[UILoaderLoader](https://github.com/rds1983/AbarimEngine/blob/master/Source/AbarimEngine/Assets/UILoader.cs)|[UI Editor](https://github.com/rds1983/AbarimEngine/wiki/Using-UI-Editor) project files
[Stylesheet](https://github.com/rds1983/AbarimEngine/blob/master/Source/AbarimEngine/Graphics2D/UI/Styles/Stylesheet.cs)|[UIStylesheetLoader](https://github.com/rds1983/AbarimEngine/blob/master/Source/AbarimEngine/Assets/UIStylesheetLoader.cs)|UI Skin in JSON