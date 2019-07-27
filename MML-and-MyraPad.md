# MML
Despite possibility to create any UI configuration in C#, it is recommended to use MML(Myra Markup Language). 

MML is XML based declarative language to describe Myra UI configurations.

I.e. following MML is equivalent to the UI from [[Quick Start Tutorial]]:
```xml
<Project>
  <Grid ColumnSpacing="8" RowSpacing="8" >
    <ColumnsProportions>
      <Proportion/>
      <Proportion/>
    </ColumnsProportions>
    <RowsProportions>
      <Proportion/>
      <Proportion/>
    </RowsProportions>
    <TextBlock Text="Hello, World!" />
    <ComboBox GridColumn="1" >
      <ListItem Text="Red" Color="#FF0000FF" />
      <ListItem Text="Green" Color="#008000FF" />
      <ListItem Text="Blue" Color="#0000FFFF" />
    </ComboBox>
    <Button Text="Show" GridRow="1" />
    <SpinButton Nullable="True" Width="100" GridColumn="1" GridRow="1" />
  </Grid>
</Project>
```

".xml" is preferred extension for files with MML.

# Saving and Loading MML
Following code loads Project from MML:
```c#
string data = File.ReadAllText(filePath);
Project project = Project.LoadFromXml(data);
```

And following code saves it:
```c#
string data = project.Save();
File.WriteAllText(filePath, data);
```

# MyraPad
MyraPad is WYSIWYG MML based UI designer. 

It is included in the Myra binary distribution, which is Myra.v.v.v.v.zip from the latest  release at https://github.com/rds1983/Myra/releases.

Following video demonstrates creation of simple main menu project in MyraPad:
https://youtu.be/oC_FCo2AbIs

It creates UI with the following MML:
```xml
<Project>
  <Panel>
    <TextBlock Text="My Awesome Game" TextColor="#FFA500FF" HorizontalAlignment="Center" />
    <VerticalMenu HorizontalAlignment="Center" VerticalAlignment="Center" >
      <MenuItem Id="_menuStartNewGame" Text="Start New Game" />
      <MenuItem Id="_menuOptions" Text="Options" />
      <MenuItem Id="_menuQuit" Text="Quit" />
    </VerticalMenu>
  </Panel>
</Project>
```
  _**Note**. MyraPad itself is made with Myra.

# Export To C#
Following video demonstrates MyraPad's Export to C#:
https://youtu.be/1j6fU6v5dwA


