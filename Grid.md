### Overview
The grid is a container. It partitions the available space into cells and places the child controls there. The partitioning configuration should be explicity set by creating Grid.Proportion objects, setting their properties and adding to either Rows or Columns.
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
[https://github.com/rds1983/Myra/blob/master/Source/Samples/Myra.Samples.GridContainer/GridGame.cs](https://github.com/rds1983/Myra/blob/master/Source/Samples/Myra.Samples.GridContainer/GridGame.cs) 

Also it demonstrates following simple widgets: TextBlock, Button, CheckBox and ComboBox.
If any of buttons is clicked, the MessageBox widget will show up.
![](https://raw.githubusercontent.com/rds1983/Myra/master/Screenshots/GridSample.png)