### Overview
In this tutorial we'll introduce the FormattedText class. It performs text rendering with wrapping & coloring.

### Tutorial
1. Create new MonoGame project and reference Myra.
2. Declare following fields in the Game class:
  ```csharp
  private SpriteBatch _batch;
  private BitmapFont _font;
  private FormattedText _formattedText;
  ```

3. Override LoadContent method with following code:
  ```csharp
  protected override void LoadContent()
  {
	base.LoadContent();

	MyraEnvironment.Game = this;
	// MyraEnvironment.IsWindowsDX = true;	Uncomment this line if MonoGame for Windows DirectX is used

	_batch = new SpriteBatch(GraphicsDevice);

	_formattedText = new FormattedText
	{
		Font = DefaultAssets.Font,
		Text = "Lorem ipsum [Green]dolor sit amet, [Red]consectetur adipisicing elit, sed do eiusmod [#AAAAAAAA]tempor incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam, quis nostrud exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat. [white]Duis aute irure dolor in reprehenderit in voluptate velit esse cillum dolore eu fugiat nulla pariatur. Excepteur sint occaecat cupidatat non proident, sunt in culpa qui officia deserunt mollit anim id est laborum!",
		Width = 500
	};
  }
  ```