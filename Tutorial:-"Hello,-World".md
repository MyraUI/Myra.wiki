### Table of Contents  
[Default Font](#default-font)

[Custom Font](#custom-font)

### Default Font
1. Create MonoGame project.
2. Add reference to Myra.
  
  _**Note**. Probably the easiest way to do it is thought the NuGet by executing `Install-Package Myra` in the console. However you can also download latest binary distribution._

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
	// MyraEnvironment.IsWindowsDX = true;	// Uncomment this line if MonoGame for Windows DirectX is used

	Window.AllowUserResizing = true;
			
	_batch = new SpriteBatch(GraphicsDevice);
	_font = DefaultAssets.Font;
  }
  ```
  The line `MyraEnvironment.Game = this;` should be called before accessing any Myra functionaly.

  _**Note**. Myra assumes that there's only one Game during the entire game cycle. Therefore Myra stores it as singleton and accesses all its services(such as GraphicsDevice)._

  Line `// MyraEnvironment.IsWindowsDX = true;` should be uncommented if MonoGame for Windows DirectX is used

  _**Note**. Myra needs to know whether the platform is Windows DX as different MonoGame versions produce different results in Texture2D.FromStream. Most significant difference is that WindowsDX version premultiplies alpha._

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
![](https://raw.githubusercontent.com/rds1983/Myra/master/Screenshots/HelloWorldSample1.png)

### Custom Font
1. Myra can load only fonts in AngelCode BMFont FNT format. So run AngelCode BMFont and select 'Mistral' font and mark "Latin + Latin Supplement":
![](https://raw.githubusercontent.com/rds1983/Myra/master/Screenshots/BMFont.png)

2. Open "Export Options" and make sure Font descriptor is set to Text.

  _**Note**. Right now, Myra can load only Text version of FNT. And only with single image file. Hopefully those constraints will be removed in future._

3. Save it. It should generate two files: minstral.fnt and mistral_0.png(or tga depending on image output type).

4. Add generated files to the project. The easiest way to do so is to create folder Assets in the project. Then copy generated files there. Finally add files to the project with "Build Action" set to "None" and with "Copy to Output Directory" set to "Copy if newer".

5. Change LoadContent method. It should have following code now:
  ```c#
  protected override void LoadContent()
  {
	base.LoadContent();

	MyraEnvironment.Game = this;
	// MyraEnvironment.IsWindowsDX = true;	Uncomment this line if MonoGame for Windows DirectX is used

	_batch = new SpriteBatch(GraphicsDevice);

	using (var stream = File.OpenRead("Assets/mistral_0.png"))
	{
		var texture = GraphicsExtension.PremultipliedTextureFromStream(stream);
		var region = new TextureRegion(texture, new Rectangle(0, 0, texture.Width, texture.Height));

		using (var fontReader = File.OpenText("Assets/mistral.fnt"))
		{
			_font = BitmapFont.CreateFromFNT(fontReader, region);
		}
	}
  }
  ```

  In the line `var texture = GraphicsExtension.PremultipliedTextureFromStream(stream);` we're loading texture and performing alpha premultiplying.

  In the line `var region = new TextureRegion(texture, new Rectangle(0, 0, texture.Width, texture.Height));` we're creating texture region that covers the entire texture.

  Finally in the line `_font = BitmapFont.CreateFromFNT(fontReader, region);` we're actually loading our font, passing previously created region as bitmap.

4. Run the application and you should see following result:
![](https://raw.githubusercontent.com/rds1983/Myra/master/Screenshots/HelloWorldSample2.png)

The full sample code is available here:
[https://github.com/rds1983/Myra/blob/master/Myra.Samples/HelloWorldSample.cs](https://github.com/rds1983/Myra/blob/master/Myra.Samples/HelloWorldSample.cs)