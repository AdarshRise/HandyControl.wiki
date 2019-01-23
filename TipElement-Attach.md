An attached property is intended to be used as a type of global property that is settable on any object. 

TipElement Contains 

<table>
<tr>
<td><b>Property</b></td>
<td><b>Description</b></td>
</tr>
<tr>
<td>Visibility</td>
<td>Gets or sets Visibility of Tip</td>
</tr>
<tr>
<td>Placement</td>
<td>Gets or sets Tip Alignment</td>
</tr>
</table>

## Usage in Xaml
First add HandyControl NameSpace
```
xmlns:controls="clr-namespace:HandyControl.Controls;assembly=HandyControl"
```
Now
```
 <Slider controls:TipElement.Visibility="Visible"/>
```

## Usage in Code-Behind
First add HandyControl Using
```
using HandyControl.Controls
```
Then
```
TipElement.SetVisibility(control, System.Windows.Visibility.Collapsed);
TipElement.SetPlacement(control, HandyControl.Data.TipPlacement.BottomRight);
```
also you can get property value
```
TipElement.GetVisibility(control);
```
