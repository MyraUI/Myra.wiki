### Overview
Myra has simple texture atlas framework. This entry describes it in detail.
### IRenderable
[IRenderable](https://github.com/rds1983/Myra/blob/master/Source/Myra/Graphics2D/IRenderable.cs) reprents something with size that can draw itself in the specified rectangle with the specified color. Many widgets properties such as Widget.Background or Image.Rendrable have IRenderable type.
### TextureRegion
[TextureRegion](https://github.com/rds1983/Myra/blob/master/Source/Myra/Graphics2D/TextureAtlases/TextureRegion.cs) describes rectangle in the texture. TextureRegion implements IRenderable. Therefore following code will work:
```c#
widget.Background = new TextureRegion(texture, new Rectangle(10, 10, 50, 50));
```
Also following:
```c#
widget.Background = new TextureRegion(texture); // If rectangle parameter is omitted, then TextureRegion covers the whole texture
```
### NinePatchRegion
### ColoredRegion
### TextureAtlas