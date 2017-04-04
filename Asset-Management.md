### Overview
Myra uses its own system of the asset management. It is fundamentally different from the MonoGame's Content Pipeline. As Myra's asset management doesnt have any sort of pipeline, but loads raw assets.

### Asset Resolver
[IAssetResolver](https://github.com/rds1983/Myra/blob/master/Myra/Assets/IAssetResolver.cs) is very simple interface, containing only one method:
```c#
	public interface IAssetResolver
	{
		Stream Open(string assetName);
	}
```
It's purpose to open a Stream for the specified assetName(i.e. 'texture.png').
Myra provides two implementations of IAssetResolver:
* [FileSystemAssetResolver](https://github.com/rds1983/Myra/blob/master/Myra/Assets/FileSystemAssetResolver.cs). It wraps [TitleContainer](https://msdn.microsoft.com/en-us/library/microsoft.xna.framework.titlecontainer.aspx) and treats assetName as file path to the asset.
* [ResourceAssetResolver](https://github.com/rds1983/Myra/blob/master/Myra/Assets/ResourceAssetResolver.cs). It opens asset from the resources.

### Creating AssetManager
You would need to provide the default AssetResolver to the AssetManager constructor in order to create it.
I.e. that code will create AssetManager working upon file folder 'Assets':
```c#
AssetManager assetManager = new AssetManager(new FileSystemAssetResolver("Assets"));
```
Or this code will create AssetManager working upon resources of specified assembly:
```c#
AssetManager assetManager = new AssetManager(new ResourceAssetResolver(myAssembly, "MyAssembly.Resources."));
```

### Loading Assets
Loading assets is could be done in the way similar to the way provided by MonoGame's Content Pipeline.
I.e. following code loads Texture2D from asset 'texture.png':
```c#
Texture2D texture = assetManager.Load<Texture2D>("texture.png");
```
Or this code loads BitmapFont from asset 'myFont.fnt':
```c#
BitmapFont font = assetManager.Load<BitmapFont>("myFont.fnt");
```

Every asset type is associated with it's own AssetLoader. Following AssetLoaders are set by default:

Type|AssetLoader Type|Description
----|----------------|-----------
Texture2D|[Texture2DLoader](https://github.com/rds1983/Myra/blob/master/Myra/Assets/Texture2DLoader.cs)|Texture in BMP, TGA, PNG, JPG, GIF or PSD format. [StbSharp](https://github.com/rds1983/StbSharp) is used for decoding.
[BitmapFont](https://github.com/rds1983/Myra/blob/master/Myra/Graphics2D/Text/BitmapFont.cs)|[BitmapFontLoader](https://github.com/rds1983/Myra/blob/master/Myra/Assets/BitmapFontLoader.cs)|Font in AngelCode's BMFont ASCII .fnt format
[SpriteSheet](https://github.com/rds1983/Myra/blob/master/Myra/Graphics2D/SpriteSheet.cs)|[SpritesheetLoader](https://github.com/rds1983/Myra/blob/master/Myra/Assets/SpritesheetLoader.cs)|SpriteSheet in LibGDX .atlas format.
[Project](https://github.com/rds1983/Myra/blob/master/Myra/Graphics2D/UI/Project.cs)|[UILoaderLoader](https://github.com/rds1983/Myra/blob/master/Myra/Assets/UILoader.cs)|[UI Editor](https://github.com/rds1983/Myra/wiki/Using-UI-Editor) project files
[Stylesheet](https://github.com/rds1983/Myra/blob/master/Myra/Graphics2D/UI/Styles/Stylesheet.cs)|[UIStylesheetLoader](https://github.com/rds1983/Myra/blob/master/Myra/Assets/UIStylesheetLoader.cs)|UI Skin in JSON