# Basics
HorizontalBox/VerticalBox are containers that layout children horizontally/vertically in one line/row.
I.e. following code layouts 3 widgets in one line:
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
It is equivalent to the following [[MML]]:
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
Note. There are white lines separating cells, because "ShowGridLines" is set to "True". It's useful property to debug the Box behavior.

# Proportions
It is possible to specify proportions for Box's cells same way as for [Grid](Grid-Layout#proportion-types).

I.e. following code will make 2nd cell fill all available height:
```c#
    var verticalBox = new VerticalBox
    {
        ShowGridLines = true,
        Spacing = 8
    };

    verticalBox.Proportions.Add(new Proportion());
    verticalBox.Proportions.Add(new Proportion
    {
        Type = ProportionType.Fill,
    });

    var textBlock1 = new TextBlock();
    textBlock1.Text = "First Text";
    verticalBox.Widgets.Add(textBlock1);

    var textButton1 = new TextButton();
    textButton1.Text = "Second Button";
    textButton1.VerticalAlignment = VerticalAlignment.Center;
    verticalBox.Widgets.Add(textButton1);

    var checkBox1 = new CheckBox();
    checkBox1.Text = "Third Checkbox";
    verticalBox.Widgets.Add(checkBox1);
```
It is equivalent to the following [[MML]]:
```xml
    <Project>
      <VerticalBox ShowGridLines="True" Spacing="8">
        <VerticalBox.Proportions>
          <Proportion />
          <Proportion Type="Fill" />
        </VerticalBox.Proportions>
        <TextBlock Text="First Text" />
        <TextButton Text="Second Button" VerticalAlignment="Center" />
        <CheckBox Text="Third Checkbox" />
      </VerticalBox>
    </Project>
```
It would result in following:

[[images/Box2.png]]

# Default Proportions

It is possible to set default value for proportions.
So following MML:
```xml
  <HorizontalBox ColumnSpacing="8" RowSpacing="8">
      <HorizontalBox.DefaultProportion Type="Auto" />
  </HorizontalBox>
```
would be equivalent to:
```xml
  <HorizontalBox ColumnSpacing="8" RowSpacing="8">
      <HorizontalBox.Proportions>
        <Proportion Type="Auto" />
        <Proportion Type="Auto" />
        <Proportion Type="Auto" />
      </HorizontalBox.Proportions>
  </HorizontalBox>
```