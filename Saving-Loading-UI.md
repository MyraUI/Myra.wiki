### Project
[Project](https://github.com/rds1983/Myra/blob/master/Source/Myra/Graphics2D/UI/Project.cs) class wraps Myra UI with the serialization functionality.

### Storage Formats
Project can be stored in two formats:

1. '.xml'. Example: [allControls.xml](https://github.com/rds1983/Myra/blob/master/Source/Samples/Myra.Samples.AllWidgets/allControls.xml)

   Following code loads Project from '.xml':
   ```c#
     string data = File.ReadAllText(filePath);
     Project project = Project.LoadFromXml(data);
   ```

   Following code saves Project to '.xml':
   ```c#
     string data = project.Save();
     File.WriteAllText(filePath, data);
   ```

2. '.ui'. Example: [allControls.ui](https://github.com/rds1983/Myra/blob/master/Source/Samples/Myra.Samples.AllWidgets/allControls.ui)

   Following code loads Project from '.ui':
   ```c#
     Project p = Project.LoadFromJson(data);
   ```
   This format is considered obsolete. Therefore there's no API to save in it.

  _**Note**. Myra UI Editor can load projects in both formats. However it saves only to '.xml'. So if a project was loaded from '.ui', it's extension would be replaced by '.xml' when it is saved.

### More '.xml' examples

Link|Description
----|-----------
[colorPickerDialog.xml](https://github.com/rds1983/Myra/blob/master/Source/Myra/Graphics2D/UI/ColorPicker/colorPickerDialog.xml)|ColorPickerDialog
[fileDialog.xml](https://github.com/rds1983/Myra/blob/master/Source/Myra.Editor/UI/File/FileDialog.xml)|FileDialog
[studio.xml](https://github.com/rds1983/Myra/blob/master/Source/Myra.UIEditor/UI/studio.xml)|Main Form of the Myra UI Editor