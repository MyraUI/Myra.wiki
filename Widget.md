Every widget in the Myra is derived from the Widget class. And it has following properties related to the layout:

Name|Type|Default|Description
----|----|-------|-----------
XHint/YHint|int|0|X/Y Addition
WidthHint/HeightHint|int?|null|Width/Height of the widget, if set to null, then it is automatically calculated
HorizontalAlignment/VerticalAlignment|enum|Depends on a widget, it's either Stretch or Left/Top|How control is horizontally/vertically aligned in the container
PaddingLeft/PaddingTop
PaddingBottom/PaddingRight|int|0|Padding
GridPositionX/GridPositionY|int|0|Position in the grid *
GridSpanX/GridSpanY|int|1|Span in the grid *