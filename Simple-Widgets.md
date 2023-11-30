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
![image](https://github.com/rds1983/Myra/assets/1057289/e133787a-313d-4e31-ae5f-2512705cbcda)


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
You can create click event by doing this:
```c#
// Button event
button.TouchDown += (s, a) =>
{
  var messageBox = Dialog.CreateMessageBox("Message", "Some message!");
  messageBox.ShowModal(_desktop);
};
```