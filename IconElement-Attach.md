An attached property is intended to be used as a type of global property that is settable on any object. 

IconElement Contains 

<table>
<tr>
<td><b>Property</b></td>
<td><b>Description</b></td>
</tr>
<tr>
<td>Geometry</td>
<td>Gets or sets the Geometry that describes the shape of this GeometryDrawing.</td>
</tr>
<tr>
<td>Width</td>
<td>Gets or sets the suggested height of the Geometry.</td>
</tr>
<tr>
<td>Height</td>
<td>Gets or sets the suggested height of the Geometry.</td>
</tr>
</table>

## Usage in Xaml
First add HandyControl NameSpace
```
xmlns:controls="clr-namespace:HandyControl.Controls;assembly=HandyControl"
```
Now
```
<Button controls:IconElement.Geometry="{StaticResources Home}" controls:IconElement.Width="120" controls:IconElement.Height="80"/>
```

## Usage in Code-Behind
First add HandyControl Using
```
using HandyControl.Controls
```
Then
```
IconElement.SetGeometry(button, Geometry);
IconElement.SetHeight(button, 50);
IconElement.SetWidth(button, 60);
```
also you can get property value
```
var geo = IconElement.GetGeometry(button);
```
