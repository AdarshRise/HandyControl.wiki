An attached property is intended to be used as a type of global property that is settable on any object. 

VisualElement Contains 

<table>
<tr>
<td><b>Property</b></td>
<td><b>Description</b></td>
</tr>
<tr>
<td>HighlightBrush</td>
<td>Gets or sets </td>
</tr>
</table>

## Usage in Xaml
First add HandyControl NameSpace
```
xmlns:controls="clr-namespace:HandyControl.Controls;assembly=HandyControl"
```
Now
```
 <Slider controls:VisualElement.HighlightBrush="Red"/>
```

## Usage in Code-Behind
First add HandyControl Using
```
using HandyControl.Controls
```
Then
```
VisualElement.SetHighlightBrush(control, Brushes.Red);
```
also you can get property value
```
VisualElement.GetHighlightBrush(control);
```
