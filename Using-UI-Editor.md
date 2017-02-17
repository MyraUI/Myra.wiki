### Sample Videos
Myra's binary distribution contains the standalone UI Editor application.
There are several video demonstrating its usage:
This is the most simple example:

[https://www.youtube.com/watch?v=wIeUBKQpKiY](https://www.youtube.com/watch?v=wIeUBKQpKiY)

This is more complicated sample. Video demonstrates creation options screen with 2x3 grid and corresponding controls:

[https://www.youtube.com/watch?v=U7FA3-mXE_o](https://www.youtube.com/watch?v=U7FA3-mXE_o)

Finally, this sample demonstrates simple workers management software screen. It shows how to add the menu bar, split pane and subgrid:

[https://www.youtube.com/watch?v=Vedza7HCcBc](https://www.youtube.com/watch?v=Vedza7HCcBc)

### Loading UI
The UI could be loaded and placed on Desktop `_host` with the following code:
```c#
var data = File.ReadAllText("Assets/awesomeGame.ui");
var ui = Serialization.LoadFromData(data);
_host.Widgets.Add(ui.Root);
```
And following code could be used to obtain reference to the ListBox with id "mainMenu" from the first video:
```c#
_mainMenuList = (ListBox) ui.Root.FindWidgetById("mainMenu");
```