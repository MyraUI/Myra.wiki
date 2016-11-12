### Default Font
1. Create MonoGame project.
2. Add reference to Myra.
  
  Probably the easiest way to do it is thought the NuGet: `Install-Package Myra`
  However you can also download latest binary distribution.
  Myra is PCL Assembly and theoretically can be used with any version of the MonoGame

3. Add following fields to your Game class:
  ```c#
  private SpriteBatch _batch;
  private BitmapFont _font;
  ```
  BitmapFont is Myra's class for the font storage and text rendering.

  _**Note**. Myra doesnt use MonoGame's SpriteFont due to it's closeness. I.e. you can't create SpriteFont in the runtime,     but it has to pass the Content Pipeline. While one of the Myra's design principles is to avoid the Content Pipeline as much   as possible and try to load everything during the runtime._

4. Override LoadContext method of your Game class and add the following code:
  ```csharp
  protected override void LoadContent()
  {
	base.LoadContent();

	MyraEnvironment.Game = this;
	// MyraEnvironment.IsWindowsDX = true;	Uncomment this line if MonoGame for Windows DirectX is used

	Window.AllowUserResizing = true;
			
	_batch = new SpriteBatch(GraphicsDevice);
	_font = DefaultAssets.Font;
  }
  ```
  In the line `MyraEnvironment.Game = this;` we pass reference to our Game to the Myra. That has to be done before    accessing any Myra functionaly as Myra will use to access the Game services(such as GraphicsDevice).

  Line `// MyraEnvironment.IsWindowsDX = true;` should be uncommented if MonoGame for Windows DirectX is used

  _**Note**. Myra does need to know whether the platform is Windows DX as different MonoGame versions produce different results in Texture2D.FromStream. Most significant different is WindowsDX version premultiplies alpha._

  In the line `_font = DefaultAssets.Font;` we initialize our font reference by the font from Myra's default assets. Later I'll show how to load a custom font. But for now we'll use default one.

5. Override Draw method and add the following code:
  ```csharp
  protected override void Draw(GameTime gameTime)
  {
	base.Draw(gameTime);

	var device = GraphicsDevice;
	device.Clear(Color.Black);

	_batch.Begin();

	_font.Draw(_batch, "Hello, World!", Point.Zero, Color.White);

	_batch.End();
  }
  ```

6. Run the application and observe the result:


