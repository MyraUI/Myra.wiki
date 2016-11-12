1. Create MonoGame project.
2. Add reference to Myra.
Probably the easiest way to do it is thought the NuGet: Install-Package Myra
However you can also download latest binary distribution.
Myra is PCL Assembly and theoretically can be used with any version of the MonoGame

3. Add following fields to your Game class:
```c#
private SpriteBatch _batch;
private BitmapFont _font;
```

BitmapFont is Myra's class for the font storage and text rendering.

_**Note**. Myra doesnt use MonoGame's SpriteFont due to it's closeness. I.e. you can't create SpriteFont in the runtime, but it has to pass the Content Pipeline. While one of the Myra's design principles is to avoid the Content Pipeline as much as possible and try to load everything during the runtime)._

4. Override LoadContext method of your Game class and add following code:
```csharp
protected override void LoadContent()
{
	base.LoadContent();

	MyraEnvironment.Game = this;

	Window.AllowUserResizing = true;
			
	_batch = new SpriteBatch(GraphicsDevice);
	_font = DefaultAssets.Font;
}
```

In the line `MyraEnvironment.Game = this;` we pass reference to our Game to the Myra. That has to be done before accessing any Myra functionaly as Myra will use to access the Game services(such as GraphicsDevice).


