Myra's binary distribution contains the standalone UI Editor application.
It's usage is demonstrated on the following video:

[https://www.youtube.com/watch?v=7p8dPgoFets](https://www.youtube.com/watch?v=7p8dPgoFets)

Then the UI could be loaded with the following code:
```c#
var data = File.ReadAllText("Assets/awesomeGame.ui");
var ui = Serialization.LoadFromData(data);
```

And following code could be used to obtain reference to the ListBox with id "mainMenu" from the video:
```c#
_mainMenuList = (ListBox) ui.Root.FindWidgetById("mainMenu");
```