All widgets except TextBox do support [FontStashSharp rich text syntax](https://github.com/FontStashSharp/FontStashSharp/wiki/Rich-Text).
I.e. if we following MML:
```xml
<Project>
  <Panel>
    <Label Text="/c[red]First /cd/tuline/n/c[blue]/tdSecond /cd/tsLine" HorizontalAlignment="Center" VerticalAlignment="Center" />
  </Panel>
</Project>
```
It would be rendered:

![image](https://user-images.githubusercontent.com/1057289/188290176-32465fca-5453-4ba1-8aa1-669ed22a4414.png)

Or if we take MML:
```xml
<Project>
  <Panel>    
   <TextButton Text="E=mc/v[-8]2/n/vdMass–energy equivalence." HorizontalAlignment="Center" VerticalAlignment="Center"/>
  </Panel>
</Project>
```

It would result in:

![image](https://user-images.githubusercontent.com/1057289/188290196-56f9fbd4-67ed-436b-9924-6c04a790bbda.png)


