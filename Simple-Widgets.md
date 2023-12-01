## Label
Label is the most basic widget that displays text. It supports [[Rich Text]].

Example code:
```c#
var label = new Label();
label.Text = "StbImageSharp";
label.Margin = new Thickness(8);
label.Border = new SolidBrush("#808000FF");
label.BorderThickness = new Thickness(8);
label.Padding = new Thickness(16);
label.Background = new SolidBrush("#008000FF");
```
It is equivalent to the following MML:
```xml
<Label Text="StbImageSharp" Margin="8" Border="#808000FF" BorderThickness="8" Padding="16" Background="#008000FF" />
```
It would display following:

![image](https://github.com/rds1983/Myra/assets/1057289/f702fe4d-6060-4421-85bb-a206b3bdb542)

## Button

Button can have any content. I.e. following code creates a Button with a Label:
```c#
Button button = new Button
{
	Content = new Label
	{
		Text = "Test"
	}
};
```

It is equivalent to the following MML:
```xml
<Button>
  <Label Text="Test" />
</Button>
```

It would display following:

![image](https://github.com/rds1983/Myra/assets/1057289/2d6ba1cf-d64b-40cd-8888-064dedc26077)

More complicated example of sized button with aligned text:
```c#
Button button = new Button
{
	Width = 100,
	Height = 30,
	Content = new Label
	{
		HorizontalAlignment = HorizontalAlignment.Center,
		VerticalAlignment = VerticalAlignment.Center,
		Text = "Test"
	}
};
```

Corresponding MML:
```xml
<Button Width="100" Height="30" HorizontalAlignment="Center" VerticalAlignment="Center" >
	<Label Text="Test" HorizontalAlignment="Center" VerticalAlignment="Center" />
</Button>
```

Image:

![image](https://github.com/rds1983/Myra/assets/1057289/8291f88d-8f33-4170-ab1a-118836a2ec2b)

Finally example of Button with image and text:
```c#
var image = new Image();
image.Renderable = new TextureRegion(Texture2D.FromFile(GraphicsDevice, "tree1.png"));

var label = new Label();
label.Text = "Test";
label.VerticalAlignment = VerticalAlignment.Center;

var horizontalStackPanel = new HorizontalStackPanel();
horizontalStackPanel.Spacing = 8;
horizontalStackPanel.HorizontalAlignment = HorizontalAlignment.Center;
horizontalStackPanel.VerticalAlignment = VerticalAlignment.Center;
horizontalStackPanel.Widgets.Add(image);
horizontalStackPanel.Widgets.Add(label);

var button = new Button();
button.Width = 100;
button.Height = 40;
button.HorizontalAlignment = HorizontalAlignment.Center;
button.VerticalAlignment = VerticalAlignment.Center;
button.Content = horizontalStackPanel;
```

MML:
```xml
<Button Width="100" Height="40" HorizontalAlignment="Center" VerticalAlignment="Center">
	<HorizontalStackPanel Spacing="8" HorizontalAlignment="Center" VerticalAlignment="Center">
		<Image Renderable="tree1.png" />
		<Label Text="Test" VerticalAlignment="Center" />
	</HorizontalStackPanel>
</Button>
```

Image:

![image](https://github.com/rds1983/Myra/assets/1057289/6620bde9-a8f5-4694-942c-2bedc16f8724)

You can create click event by doing this:
```c#
// Button event
button.TouchDown += (s, a) =>
{
  var messageBox = Dialog.CreateMessageBox("Message", "Some message!");
  messageBox.ShowModal(_desktop);
};
```