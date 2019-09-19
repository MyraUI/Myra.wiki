# Layout Properties
Every widget has following properties related to the layout:

Name|Type|Default|Description
----|----|-------|-----------
Left/Top|int|0|X/Y Addition
Width/Height|int?|null|Width/Height of the widget, if set to null, then it is automatically calculated
HorizontalAlignment/VerticalAlignment|enum|Depends on a widget, it's either Stretch or Left/Top|How control is horizontally/vertically aligned in the container
PaddingLeft/PaddingTop PaddingBottom/PaddingRight|int|0|Padding
GridColumn/GridRow|int|0|Position in the grid
GridColumnSpan/GridRowSpan|int|1|Span in the grid

**Note**. Properties which names start with 'Grid' are used only in the Grid container.

# Panel
Panel is simple container. Following code demonstrates usage of layout properties with it:
```C#
    var panel = new Panel();
    var positionedText = new TextBlock();
    positionedText.Text = "Positioned Text";
    positionedText.Left = 50;
    positionedText.Top = 100;
    panel.Widgets.Add(positionedText);

    var paddedCenteredButton = new TextButton();
    paddedCenteredButton.Text = "Padded Centered Button";
    paddedCenteredButton.PaddingLeft = 8;
    paddedCenteredButton.PaddingRight = 8;
    paddedCenteredButton.PaddingTop = 8;
    paddedCenteredButton.PaddingBottom = 8;
    paddedCenteredButton.HorizontalAlignment = HorizontalAlignment.Center;
    paddedCenteredButton.VerticalAlignment = VerticalAlignment.Center;
    panel.Widgets.Add(paddedCenteredButton);

    var rightBottomText = new TextBlock();
    rightBottomText.Text = "Right Bottom Text";
    rightBottomText.Left = -30;
    rightBottomText.Top = -20;
    rightBottomText.HorizontalAlignment = HorizontalAlignment.Right;
    rightBottomText.VerticalAlignment = VerticalAlignment.Bottom;
    panel.Widgets.Add(rightBottomText);

    var fixedSizeButton = new TextButton();
    fixedSizeButton.Text = "Fixed Size Button";
    fixedSizeButton.Width = 110;
    fixedSizeButton.Height = 80;
    panel.Widgets.Add(fixedSizeButton);
```

It is equivalent to the following [[MML]]:
```xml
<Project>
  <Panel>
    <TextBlock Text="Positioned Text" Left="50" Top="100" />
    <TextButton Text="Padded Centered Button" PaddingLeft="8" PaddingRight="8" PaddingTop="8" PaddingBottom="8" HorizontalAlignment="Center" VerticalAlignment="Center" />
    <TextBlock Text="Right Bottom Button" Left="-30" Top="-20" HorizontalAlignment="Right" VerticalAlignment="Bottom" />
    <TextButton Text="Fixed Size Button" Width="110" Height="80" />
  </Panel>
</Project>
```

It would result in following UI:

[[images/Panel.png]]