An attached property is intended to be used as a type of global property that is settable on any object. 

WindowAttach Contains 

<table>
<tr>
<td><b>Property</b></td>
<td><b>Description</b></td>
</tr>
<tr>
<td>IsDragElement</td>
<td>Gets or sets Objects Draggable</td>
</tr>
</table>

## Usage in Xaml
First add HandyControl NameSpace
```
xmlns:controls="clr-namespace:HandyControl.Controls;assembly=HandyControl"
```
Now
```
 <Border controls:WindowAttach.IsDragElement="True"/>
```

## Usage in Code-Behind
First add HandyControl Using
```
using HandyControl.Controls
```
Then
```
WindowAttach.SetIsDragElement(control, True);
```
also you can get property value
```
WindowAttach.GetIsDragElement(control);
```
