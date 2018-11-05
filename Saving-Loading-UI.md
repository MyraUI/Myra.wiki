Myra UI can be stored in two formats:
1. XML. An example of such format is this file: [https://github.com/rds1983/Myra/blob/master/Source/Samples/Myra.Samples.AllWidgets/allControls.xml](https://github.com/rds1983/Myra/blob/master/Source/Samples/Myra.Samples.AllWidgets/allControls.xml)
Following code loads Project from XML:
```c#
  Project project = Project.LoadFromXml(data);
```
Following code saves Project to XML:
```c#
  string data = project.Save();
```

2. JSON. It uses Newtonsoft.Json serialization engine. An example of such format is this file: [https://github.com/rds1983/Myra/blob/master/Source/Samples/Myra.Samples.AllWidgets/allControls.ui](https://github.com/rds1983/Myra/blob/master/Source/Samples/Myra.Samples.AllWidgets/allControls.ui)

```c#
  Project p = Project.LoadFromJson(data);
```
This format is considered obsolete. Therefore there's no API to save in it.
  _**Note**. Myra UI Editor can load projects in both formats. However it saves only in XML. If a project was loaded from .ui, it's extension would be replaced by .xml when it is saved.