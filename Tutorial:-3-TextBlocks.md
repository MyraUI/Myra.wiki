### Overview
In this tutorial we'll introduce the UI framework by rendering 3 different text blocks. More specifically we'll introduce Desktop object, which is central UI hub. Then the TextBlock widget, which is simple widget for rendering text. Finally we'll demonstrate manipulation with different layout properties. Every widget in the Myra is derived from the Widget class. And it has following properties related to the layout:

Name|Type|Default|Description
----|----|-------|-----------
XHint|int|0|X Addition
YHint|int|0|Y Addition
WidthHint|int?|null|Width of the widget, if set to null, then it is automatically calculated
WidthHint|int?|null|Height of the widget, if set to null, then it is automatically calculated
HorizontalAlignment|enum|Depends on a widget, it's either Stretch or Left|How control is horizontally aligned in the container
VerticalAlignment|enum|Depends on a widget, it's either Stretch or Top|How control is horizontally aligned in the container
Padding|PaddingInfo|PaddingInfo.Zero|Padding
GridPosition|Point|Point.Zero|Position in the grid *
GridSpan|Point|Point(1, 1)|Span in the grid *

* Last two properties are valid only when the container is Grid(will be demonstrated in the next tutorial).

### Tutorial
1. Create new MonoGame project and reference Myra.
2. Declare following field in the Game class:
  ```csharp
  private Desktop _host;
  ```
  
  Desktop is central UI object and top container.
3. Override LoadContent method with following code:
  ```csharp
  protected override void LoadContent()
  {
 	base.LoadContent();

	MyraEnvironment.Game = this;
	// MyraEnvironment.IsWindowsDX = true;	Uncomment this line if MonoGame for Windows DirectX is used

	Widget.DrawFrames = true;

	_host = new Desktop();

	var textBlock1 = new TextBlock
	{
		Text = "Hello, World!",
		TextColor = Color.Red,
		XHint = 100,
		YHint = 50
	};

	var textBlock2 = new TextBlock
	{
		Text = "Hello, World!",
		TextColor = Color.Green,
		HorizontalAlignment = HorizontalAlignment.Center,
		VerticalAlignment = VerticalAlignment.Center,
		Font = DefaultAssets.FontSmall,
		Padding = new PaddingInfo
		{
			Left = 16,
			Right = 8,
			Top = 16,
			Bottom = 8
		},
	};

	var textBlock3 = new TextBlock
	{
		Text = "Hello, [Red]World!",
		TextColor = Color.Blue,
		HorizontalAlignment = HorizontalAlignment.Right,
		VerticalAlignment = VerticalAlignment.Bottom,
		WidthHint = 50
	};

	_host.Widgets.Add(textBlock1);
	_host.Widgets.Add(textBlock2);
	_host.Widgets.Add(textBlock3);
  }
  ```

  The code is quite obvious here. Probably only textBlock3 creation may be confusing. There we made it so the initial color is blue(TextColor = Color.Blue). And it is switched to red ([Red]) before the word 'World!'. Also textBlock has it's width set explicity(WidthHint = 50). Therefore it takes two lines as the text doesnt fit in that width.

4. Override Draw method with the following code:
  ```csharp
  protected override void Draw(GameTime gameTime)
  {
	base.Draw(gameTime);
	GraphicsDevice.Clear(Color.Black);

	_host.Bounds = new Rectangle(0, 0, GraphicsDevice.PresentationParameters.BackBufferWidth, GraphicsDevice.PresentationParameters.BackBufferHeight);
	_host.Render();
  }
  ```

  Every draw we update the Desktop bounds(though it isn't required to be updated every draw) and perform the drawing.

5. Run the application and observe the following result:
![](https://raw.githubusercontent.com/rds1983/Myra/master/Screenshots/TextBlocksSample.png)

The full sample code is available here:
[https://github.com/rds1983/Myra/blob/master/Myra.Samples/TextBlocksSample.cs](https://github.com/rds1983/Myra/blob/master/Myra.Samples/TextBlocksSample.cs) 