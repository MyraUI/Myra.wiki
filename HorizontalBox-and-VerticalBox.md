HorizontalBox/VerticalBox is container that layouts children horizontally/vertically in one line/row.
I.e. following code layouts 3 widgets:
```c#
    var horizontalBox = new HorizontalBox
    {
        horizontalBox.ShowGridLines = true,
        horizontalBox.Spacing = 8
    };

    var textBlock1 = new TextBlock();
    textBlock1.Text = "First Text";
    horizontalBox.Widgets.Add(textBlock1);

    var textButton1 = new TextButton();
    textButton1.Text = "Second Button";
    horizontalBox.Widgets.Add(textButton1);

    var checkBox1 = new CheckBox();
    checkBox1.Text = "Third Checkbox";

    horizontalBox.Widgets.Add(checkBox1);
```
It is equivalent to the following MML:
```xml
    <Project>
      <HorizontalBox ShowGridLines="True" Spacing="8">
        <TextBlock Text="First Text" />
        <TextButton Text="Second Button" />
        <CheckBox Text="Third Checkbox" />
      </HorizontalBox>
    </Project>
```
It would result in following:

[[images/Box1.png]]