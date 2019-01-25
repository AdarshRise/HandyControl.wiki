# Usage
First add HandyControl refrence
```
xmlns:controls="clr-namespace:HandyControl.Controls;assembly=HandyControl"
```
then in your xaml
```
<controls:WaterfallPanel>
  <TextBlock Text="Content"/>
</controls:WaterfallPanel>
```
# Properties
### Groups
Number of items to be placed in each column (if you set Orientation to Horizontal) or Row (if you set Orientation to Vertical)
```
<controls:WaterfallPanel Group="2">
  <TextBlock Text="Content"/>
<TextBlock Text="Content"/>
<TextBlock Text="Content"/>
</controls:WaterfallPanel>
```
### Orientation
Specifies the position of the items inside the panel
```
<controls:WaterfallPanel Orientation="Vertical">
  <TextBlock Text="Content"/>
<TextBlock Text="Content"/>
</controls:WaterfallPanel>
```
### Attached Properties
you can use Attached Properties
if you want to use FluidMoveBehavior, you should use **PanelElement** Attached Property, For more information about **PanelElement**, see [here](PanelElement-Attach)
```
<controls:WaterfallPanel Groups="3" controls:PanelElement.FluidMoveBehavior="{StaticResource BehaviorXY200}">
 <TextBlock Text="Content"/>
<TextBlock Text="Content"/>
<TextBlock Text="Content"/>
<TextBlock Text="Content"/>
</controls:WaterfallPanel>
```
### FluidMoveBehavior includes the following Behavior
* * **BehaviorX200**
* * **BehaviorX400**
* * **BehaviorY200**
* * **BehaviorY400**
* * **BehaviorXY200**
* * **BehaviorXY400**
***

![](https://github.com/ghost1372/HandyControl/blob/master/Resources/WaterfallPanel.png)