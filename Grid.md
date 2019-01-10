### Overview
Grid is a container. It partitions the available space into cells and places the child controls there. The partitioning configuration should be explicity set by creating Grid.Proportion objects, setting their properties and adding to either RowsProportions or ColumnsProportions property.

Every Grid child Widget should also explicity specify what cell(s) it will occupy and by setting properties GridPositionX, GridPositionY, GridSpanX and GridSpanY.

I.e. following code will create simple 2x2 grid with 8 pixels spacing beetween rows and columns, then populate with 3 child widgets:
```c#
var grid = new Grid()
{
	ColumnSpacing = 8,
	RowSpacing = 8
};

grid.ColumnsProportions.Add(new Grid.Proportion(Grid.ProportionType.Auto));
grid.ColumnsProportions.Add(new Grid.Proportion(Grid.ProportionType.Auto));
grid.RowsProportions.Add(new Grid.Proportion(Grid.ProportionType.Auto));
grid.RowsProportions.Add(new Grid.Proportion(Grid.ProportionType.Auto));

var button1 = new TextButton
{
	Text = "Label"
};
grid.Widgets.Add(button1);

var button2 = new TextButton
{
	Text = "Long label",
	GridPositionX = 1
};
grid.Widgets.Add(button2);

var button3 = new TextButton
{
	Text = "Very long label",
	GridPositionY = 1,
	GridSpanX = 2
};
grid.Widgets.Add(button3);

_desktop.Widgets.Add(grid);
```
This code would render following:



Grid.Proportion class contains two properties: Type(enum) and Value(float). The Type could have following values:

Name|Description
----|-----------
Auto|The column/row is sized automatically based on the widget with the biggest width/height
Pixels|The column/row has fixed size in pixels specified by the Value property
Part|The column/row size is calculated by following formula: size=(Value*availableSpace)/totalParts. Where availableSpace is space left after processing Auto and Pixels columns/rows. And totalParts is sum of all columns/rows' Value where Type is Part. totalParts could be explicity set by setting Grid.TotalColProportionPart/Grid.TotalRowProportionPart
Fill|The column/row takes all unused space

Also every Widget contains two properties that are used only in the Grid: GridPosition, GridSpan. The first one specifies column and row of the widget. And the second it's span.

### Sample Description
Following sample demonstrates the grid capabilities:
[https://github.com/rds1983/Myra/blob/master/samples/Myra.Samples.GridContainer/GridGame.cs](https://github.com/rds1983/Myra/blob/master/samples/Myra.Samples.GridContainer/GridGame.cs) 

Also it demonstrates following simple widgets: TextBlock, Button, CheckBox and ComboBox.
If any of buttons is clicked, the MessageBox widget will show up.
![](https://raw.githubusercontent.com/rds1983/Myra/master/images/GridSample.png)