# Overview
Static method `Stylesheet.LoadFromSource` loads a stylesheet. 

It has following signature:
```c#
    public static Stylesheet LoadFromSource(string stylesheetXml,
        Func<string, IRenderable> textureGetter,
        Func<string, SpriteFont> fontGetter);
```

`stylesheetXml` is string, containing stylesheet XML data. Following link is example of such data(default Myra UI stylesheet): https://github.com/rds1983/Myra/blob/master/src/Myra/Resources/default_ui_skin.xml
 
`textureGetter` and `fontGetter` are methods, returning correspondengly images and fonts by their ids(which are used in the stylesheet).

Following code sets loaded stylesheet as current:
```c#
    Stylesheet.Current = stylesheet;
```

  _**Note**. The default style is being applied to the widget in the moment of the creation. Therefore all changes 
to **Stylesheet.Current** should be done before the UI is created._
