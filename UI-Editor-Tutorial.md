1. Create new MonoGame project.
2. [Reference Myra](https://github.com/rds1983/Myra/wiki/Adding-Reference-to-Myra).
3. Create "UI" folder in the project. So the project structure would look like following:
![](https://raw.githubusercontent.com/rds1983/Myra/master/Screenshots/ThoroughTutorial1.png)
4. Download latest Myra binary release(Myra.v.v.v.v.zip) from here: https://github.com/rds1983/Myra/releases
5. Unpack Myra binary release and run Myra.UIEditor.exe
6. Make simple main menu screen UI and save/export it into the "UI" folder as it is demonstrated in this video:
https://www.youtube.com/watch?v=v6Y5744dAKw

  _**Note**. First of all we add Panel(which is simple container) as root. Then we add TextBlock and VerticalMenu. Notice 
  that we have assigned ids of some widgets. Those widgets will be exported as class fields. Also notice that we've saved 
  the project twice. Since the Export To CS parameters(Namespace, Class Name and Output Path) are also stored in the .ui 
  file, we had to save second time after setting it._

7. Now "UI" folder should contain 3 new files. Add them to the project. And the project structure would look following:

