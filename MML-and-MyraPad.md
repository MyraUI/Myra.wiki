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

# MyraPad
MyraPad is MML based UI designer. It is included in the Myra binary distribution, which is Myra.v.v.v.v.zip from the latest  release at https://github.com/rds1983/Myra/releases.

Following video demonstrates creation of simple main menu project in MyraPad:
https://youtu.be/oC_FCo2AbIs

  _**Note**. First of all we added Panel(which is simple container) as root. Then we added TextBlock and VerticalMenu with three items.


