An attached property is intended to be used as a type of global property that is settable on any object. 

BorderElement Contains 

<table>
<tr>
<td><b>Property</b></td>
<td><b>Description</b></td>
</tr>
<tr>
<td>CornerRadius</td>
<td>Gets or sets Rounding the corners of the controls.</td>
</tr>
</table>

## Usage in Xaml
First add HandyControl NameSpace
```
xmlns:controls="clr-namespace:HandyControl.Controls;assembly=HandyControl"
```
Now
```
<Button controls:BorderElement.CornerRadius="2"/>
```

## Usage in Code-Behind
First add HandyControl Using
```
using HandyControl.Controls
```
Then
```
BorderElement.SetCornerRadius(control, new System.Windows.CornerRadius(2));
```
also you can get property value
```
BorderElement.GetCornerRadius(control);
```
