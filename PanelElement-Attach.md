An attached property is intended to be used as a type of global property that is settable on any object. 

PanelElement Contains 

<table>
<tr>
<td><b>Property</b></td>
<td><b>Description</b></td>
</tr>
<tr>
<td>FluidMoveBehavior</td>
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
<controls:WaterfallPanel controls:PanelElement.FluidMoveBehavior="{StaticResource BehaviorXY200}"/>

```

## Usage in Code-Behind
First add HandyControl Using
```
using HandyControl.Controls
```
Then
```
PanelElement.SetFluidMoveBehavior(control, FluidMoveBehavior);

```
also you can get property value
```
PanelElement.GetFluidMoveBehavior(control);
```
