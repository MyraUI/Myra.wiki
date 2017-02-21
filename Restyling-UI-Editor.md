### Overview
Myra UI Editor could be restyled through the plugin. This guide will describe how to archieve that.

### Restyling
1. Create a new Class Library project.
2. Add reference to MonoGame.Framework.DesktopGL (i.e. through NuGet `install-package MonoGame.Framework.DesktopGL`)
3. Add reference to Myra (`install-package Myra` or reference Myra.dll from the binary distribution)
3. Add reference to Myra.Editor (i.e. `install-package Myra.Editor` or reference Myra.Editor.dll from the binary distribution)
4. Create a class that implements IUIEditorPlugin interface. It has only one method OnLoad. Which will be called by the UI Editor in the beginning and therefore could be used to perform the restyling. I.e. following implementation will turn all menu labels color to yellow:
  ```c#
  public class Plugin: IUIEditorPlugin
  { 
  	public void OnLoad()
  	{
  		var stylesheet = DefaultAssets.UIStylesheet;

  		stylesheet.HorizontalMenuStyle.MenuItemStyle.LabelStyle.TextColor = Color.Yellow;
  		stylesheet.VerticalMenuStyle.MenuItemStyle.LabelStyle.TextColor = Color.Yellow;
  	}
  }
  ```
5. Compile the project.
6. Copy resulting .dll to the same folder with Myra.UIEditor.exe
7. Edit Myra.UIEditor.exe.config and add following line to the appSettings tag:

  ```xml
<add key="PluginPath" value="_your_library_name_.dll" />
  ```
8. Start the Myra UIEditor and you should see the restyling applied:
![](https://raw.githubusercontent.com/rds1983/Myra/master/Screenshots/RestyledUIEditor_21_02_2017.png)