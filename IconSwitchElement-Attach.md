An attached property is intended to be used as a type of global property that is settable on any object. 

IconSwitchElement Contains 

<table>
<tr>
<td><b>Property</b></td>
<td><b>Description</b></td>
</tr>
<tr>
<td>GeometrySelected</td>
<td>Gets or sets the Geometry that describes the shape of this GeometryDrawing.</td>
</tr>
</table>

## Usage in Xaml
First add HandyControl NameSpace
```
xmlns:controls="clr-namespace:HandyControl.Controls;assembly=HandyControl"
```
Now
```
<ToggleButton controls:IconSwitchElement.GeometrySelected="{StaticResources Home}"/>
```

## Usage in Code-Behind
First add HandyControl Using
```
using HandyControl.Controls
```
Then
```
IconSwitchElement.SetGeometrySelected(control, Geometry);
```
also you can get property value
```
var geo = IconSwitchElement.GetGeometrySelected(control);
```
