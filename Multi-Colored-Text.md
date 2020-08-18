All static text widgets(i.e. Label) support multi-colored text through special command `\c[ ... ]`.
I.e.
```c#
  _label.Text = @"This is \c[red]colored \c[#00f0fa]ext, \c[white]color could be set either \c[lightGreen]by name or \c[#fa9000]by hex code";
```
Which is equivalent to the following MML:
```xml
<Project>
  <Label Text="This is \c[red]colored \c[#00f0fa]ext, \c[white]color could be set either \c[lightGreen]by name or \c[#fa9000]by hex code" />
</Project>
```
It would result in following:
[[images/MultiColoredText.png]]

As seen in the sample, a color could be set either by hex code or by name. Latter way is case insensitive. Static property **ColorStorage.Colors** contains supported colors.