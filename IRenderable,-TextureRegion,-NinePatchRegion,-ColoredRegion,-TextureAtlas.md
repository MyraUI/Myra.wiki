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
// If rectangle parameter is omitted, then TextureRegion covers the whole texture
widget.Background = new TextureRegion(texture);
```
### NinePatchRegion
[NinePatchRegion](https://github.com/rds1983/Myra/blob/master/Source/Myra/Graphics2D/TextureAtlases/NinePatchRegion.cs) represents region with unstrechable border and strechable center. It could be used following way:
```c#
widget.Background = new NinePatchRegion(texture, new Rectangle(10, 10, 50, 50), 
                                        new PaddingInfo {Left = 2, Right = 2, Top = 2, Bottom = 2});
```
### ColoredRegion

### TextureAtlas