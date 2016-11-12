1. **Create MonoGame project**
2. **Add reference to Myra**
Probably the easiest way to do it is thought the NuGet: Install-Package Myra
However you can also download latest binary distribution.
Myra is PCL Assembly and theoretically can be used with any version of the MonoGame

3. Add following fields to your Game class:
```c#
private SpriteBatch _batch;
private BitmapFont _font;
```

Override LoadContext method of your Game class and add following code:
`csharp
`