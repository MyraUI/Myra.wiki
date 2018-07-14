Restyling through code is easy. There's a static object **Stylesheet.Current** that handles all default widget styles.  
I.e. following code will make all textblocks green:
```c#
  Stylesheet.Current.TextBlockStyle.TextColor = Color.Green;
```
  _**Note**. Default style is being applied to the widget in the moment of the creation. Therefore all changes to **Stylesheet.Current** before UI is created._



