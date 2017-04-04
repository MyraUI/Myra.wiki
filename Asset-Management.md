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
* [FileSystemAssetResolver](https://github.com/rds1983/Myra/blob/master/Myra/Assets/FileSystemAssetResolver.cs). It wraps [TitleContainer](https://msdn.microsoft.com/en-us/library/microsoft.xna.framework.titlecontainer.aspx) and treats assetName as path to the asset.
* [ResourceAssetResolver](https://github.com/rds1983/Myra/blob/master/Myra/Assets/ResourceAssetResolver.cs). 

### Creating AssetManager
