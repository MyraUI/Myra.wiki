1. Create new MonoGame or FNA project.
2. [Reference Myra](https://github.com/rds1983/Myra/wiki/Adding-Reference-to-Myra).
3. Create "UI" folder in the project. So the project structure would look like following:
![](https://raw.githubusercontent.com/rds1983/Myra/master/images/ThoroughTutorial1.png)

4. Download latest Myra binary release(Myra.v.v.v.v.zip) from here: https://github.com/rds1983/Myra/releases
5. Unpack Myra binary release and run MyraPad.exe
6. Copy/paste following xml in the MyraPad:
```xml
<Project>
  <Panel>
    <TextBlock Text="My Game" TextColor="#84ADB7FF" HorizontalAlignment="Center" />
    <VerticalMenu HorizontalAlignment="Center" VerticalAlignment="Center" >
      <MenuItem Id="_menuItemStartNewGame" Text="Start New Game" />
      <MenuItem Id="_menuItemOptions" Text="Options" />
      <MenuItem Id="_menuItemQuit" Text="Quit" />
    </VerticalMenu>
    <TextBlock Text="Version 0.8" TextColor="#FFA500FF" HorizontalAlignment="Right" VerticalAlignment="Bottom" />
  </Panel>
</Project>
```
6. Make simple main menu screen UI and save/export it into the "UI" folder as it is demonstrated in this video:
https://www.youtube.com/watch?v=v6Y5744dAKw

  _**Note**. First of all we added Panel(which is simple container) as root. Then we added TextBlock and VerticalMenu with three items. Notice that we have assigned ids of some widgets. Those widgets will be exported as class fields. In the end we saved the project and exported it as CS.

7. Now "UI" folder should contain 3 new files: mainMenu.ui, MainMenu.cs and MainMenu.Generated.cs. Add last two to the project. So the project structure would look following:

![](https://raw.githubusercontent.com/rds1983/Myra/master/images/ThoroughTutorial2.png)

8. Add following fields in the Game class:
  ```c#
  private Desktop _host;
  private MainMenu _mainMenu;
  ```
9. Add following code to the constructor to make the mouse cursor visible:
  ```c#
  IsMouseVisible = true;
  ```
10. Add following code in the LoadContent method:
  ```c# 
  MyraEnvironment.Game = this;

  _mainMenu = new MainMenu();
  _host = new Desktop();
  _host.Widgets.Add(_mainMenu);

  _mainMenu._menuItemStartNewGame.Selected += (s, a) =>
  {
    var messageBox = Dialog.CreateMessageBox("Main Menu", "Start New Game");
    messageBox.ShowModal(_host);
  };

  _mainMenu._menuItemQuit.Selected += (s, a) => { Exit(); };
  ```
11. Add following code to the Draw method:
  ```c#
  GraphicsDevice.Clear(Color.Black);

  _host.Bounds = new Rectangle(0, 0, GraphicsDevice.PresentationParameters.BackBufferWidth, GraphicsDevice.PresentationParameters.BackBufferHeight);
  _host.Render();
  ```

It would result in following:
![](https://raw.githubusercontent.com/rds1983/Myra/master/images/ThoroughTutorial.gif)

Sample Code: https://raw.githubusercontent.com/wiki/rds1983/Myra/Files/Game1.zip