1. Create MonoGame project.
2. [Add reference to the Myra](Adding-Reference-to-Myra).
3. Add following fields to your Game class:
  ```c#
  private SpriteBatch _batch;
  private BitmapFont _font;
  ```
  BitmapFont is MonoGame.Extended's class for the font storage and text rendering.

4. Override LoadContext method of your Game class and add the following code:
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
  The line `MyraEnvironment.Game = this;` should be called before accessing any Myra functionaly.

  _**Note**. Myra assumes that there's only one Game during the entire game cycle. Therefore Myra stores it as singleton and accesses all its services(such as GraphicsDevice)._

  In the line `_font = DefaultAssets.Font;` we initialize our font reference by the font from Myra's default assets.

5. Override Draw method and add the following code:
  ```csharp
  protected override void Draw(GameTime gameTime)
  {
	base.Draw(gameTime);

	var device = GraphicsDevice;
	device.Clear(Color.Black);

	_batch.Begin();

	_batch.DrawString(_font, "Hello, World!", Vector2.Zero, Color.White);

	_batch.End();
  }
  ```

6. Run the application and observe the result:
![](https://raw.githubusercontent.com/rds1983/Myra/master/Screenshots/HelloWorldSample1.png)