1. Create MonoGame/FNA project.
2. [Reference Myra](https://github.com/rds1983/Myra/wiki/Adding-Reference-to-Myra). Then add the following using statements:
  ```c#
  using Myra;
  using Myra.Graphics2D.UI;
  ```
3. Add following code to the constructor to make the mouse cursor visible:
  ```c#
  IsMouseVisible = true;
  ```
4. Add following field to the Game class:
  ```c#
  private Desktop _desktop;
  ```
5. Add following code in the LoadContent method, which will create 2x2 grid and populate it with some widgets:
  ```c# 
  MyraEnvironment.Game = this;

  var grid = new Grid
  {
	RowSpacing = 8,
	ColumnSpacing = 8
  };

  grid.ColumnsProportions.Add(new Proportion(ProportionType.Auto));
  grid.ColumnsProportions.Add(new Proportion(ProportionType.Auto));
  grid.RowsProportions.Add(new Proportion(ProportionType.Auto));
  grid.RowsProportions.Add(new Proportion(ProportionType.Auto));

  var helloWorld = new Label
  {
    Id = "label",
    Text = "Hello, World!"
  };
  grid.Widgets.Add(helloWorld);

  // ComboBox
  var combo = new ComboBox
  {
	GridColumn = 1,
	GridRow = 0
  };

  combo.Items.Add(new ListItem("Red", Color.Red));
  combo.Items.Add(new ListItem("Green", Color.Green));
  combo.Items.Add(new ListItem("Blue", Color.Blue));
  grid.Widgets.Add(combo);

  // Button
  var button = new TextButton
  {
	GridColumn = 0,
	GridRow = 1,
	Text = "Show"
  };

  button.Click += (s, a) =>
  {
	var messageBox = Dialog.CreateMessageBox("Message", "Some message!");
	messageBox.ShowModal(_desktop);
  };

  grid.Widgets.Add(button);

  // Spin button
  var spinButton = new SpinButton
  {
	GridColumn = 1,
	GridRow = 1,
	Width = 100,
	Nullable = true
  };
  grid.Widgets.Add(spinButton);

  // Add it to the desktop
  _desktop = new Desktop();
  _desktop.Root = grid;
  ```
6. Add following code to the Draw method:
  ```c#
  GraphicsDevice.Clear(Color.Black);
  _desktop.Render();
 ```

It would result in following:
![](https://raw.githubusercontent.com/rds1983/Myra/master/images/QuickStart.gif)
