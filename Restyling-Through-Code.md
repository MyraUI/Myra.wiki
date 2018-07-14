Restyling through code is easy. There's a static object **Stylesheet.Current** that contains all default widget styles.
I.e. following code will make all textblocks green:
```c#
  Stylesheet.Current.TextBlockStyle.TextColor = Color.Green;
```
Now every TextBlock created with empty constructor will have green text.

  _**Note**. The default style is being applied to the widget in the moment of the creation. Therefore all changes 
to **Stylesheet.Current** should be done before the UI is created._









