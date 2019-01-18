An attached property is intended to be used as a type of global property that is settable on any object. 

BackgroundSwitchElement Contains 

<table>
<tr>
<td><b>Property</b></td>
<td><b>Description</b></td>
</tr>
<tr>
<td>MouseHoverBackground</td>
<td>Gets or sets the background color of the Controls.</td>
</tr>
<tr>
<td>MouseDownBackground</td>
<td>Gets or sets the background color of the Controls.</td>
</tr>
</table>

## Usage in Xaml
First add HandyControl NameSpace
```
xmlns:controls="clr-namespace:HandyControl.Controls;assembly=HandyControl"
```
Now
```
<Button controls:BackgroundSwitchElement.MouseHoverBackground="Red"/>
```

## Usage in Code-Behind
First add HandyControl Using
```
using HandyControl.Controls
```
Then
```
BackgroundSwitchElement.SetMouseHoverBackground(control, Brushes.Red);
BackgroundSwitchElement.SetMouseDownBackground(control, Brushes.Red);
```
also you can get property value
```
BackgroundSwitchElement.GetMouseHoverBackground(control);
BackgroundSwitchElement.GetMouseDownBackground(control);
```
