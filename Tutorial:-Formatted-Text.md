### Overview
In this tutorial we'll introduce the FormattedText class. It performs text rendering with wrapping & coloring.

### Tutorial
1. Create new MonoGame project and [reference Myra](https://github.com/rds1983/Myra/wiki/Adding-Reference-to-Myra).
2. Declare following fields in the Game class:
  ```csharp
  private SpriteBatch _batch;
  private FormattedText _formattedText;
  ```

3. Override the LoadContent method with the following code:
  ```csharp
  protected override void LoadContent()
  {
	base.LoadContent();

	MyraEnvironment.Game = this;

	_batch = new SpriteBatch(GraphicsDevice);

	_formattedText = new FormattedText
	{
		Font = DefaultAssets.Font,
		Text = "Lorem ipsum [Green]dolor sit amet, [Red]consectetur adipisicing elit, sed do eiusmod [#AAAAAAAA]tempor incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam, quis nostrud exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat. [white]Duis aute irure dolor in reprehenderit in voluptate velit esse cillum dolore eu fugiat nulla pariatur. Excepteur sint occaecat cupidatat non proident, sunt in culpa qui officia deserunt mollit anim id est laborum!",
		Width = 500
	};
  }
  ```

  Notice that Text field has color declaration like `[Green]` brackets are used to specify which color to switch to. Color can be specified either by name (`[Green]`) or by value in RGBA form (`[#AAAAAAAA]`). Coloring can be turned off by setting FormattedText's IsColored field to false. Then color declarations would be treated as ordinary text.

 Also notice that we've set Width to 500. It'll turn on the wrapping. Setting Width to null will turn off the wrapping and make text render as single line.

4. Override Draw method with the following code:
  ```csharp
  protected override void Draw(GameTime gameTime)
  {
	var device = GraphicsDevice;
	device.Clear(Color.Black);

	_batch.Begin();

	_formattedText.Draw(_batch, Point.Zero, Color.LightBlue);

	_batch.End();
  }
  ```

5. Run the application and observe the following result:
![](https://raw.githubusercontent.com/rds1983/Myra/master/Screenshots/FormattedTextSample.png)

The full sample code is available here:
[https://github.com/rds1983/Myra/tree/master/Source/Samples/Myra.Samples.FormattedTextSample](https://github.com/rds1983/Myra/tree/master/Source/Samples/Myra.Samples.FormattedTextSample) 