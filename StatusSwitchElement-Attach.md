An attached property is intended to be used as a type of global property that is settable on any object. 

StatusSwitchElement Contains 

<table>
<tr>
<td><b>Property</b></td>
<td><b>Description</b></td>
</tr>
<tr>
<td>CheckedElement</td>
<td>Gets or sets </td>
</tr>
<tr>
<td>HideUncheckedElement</td>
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
 <ToggleButton IsChecked="True" Style="{StaticResource ToggleButtonCustom}" controls:StatusSwitchElement.HideUncheckedElement="True">
                            <controls:StatusSwitchElement.CheckedElement>
                                <Border>
                                    <Ellipse Fill="{DynamicResource PrimaryBrush}" StrokeThickness="1" Stroke="{DynamicResource BorderBrush}"/>
                                </Border>
                            </controls:StatusSwitchElement.CheckedElement>
                            <Border>
                                <Ellipse Fill="{DynamicResource BorderBrush}" StrokeThickness="1" Stroke="{DynamicResource BorderBrush}"/>
                            </Border>
                        </ToggleButton>
```

## Usage in Code-Behind
First add HandyControl Using
```
using HandyControl.Controls
```
Then
```
StatusSwitchElement.SetHideUncheckedElement(control, True);
```
also you can get property value
```
StatusSwitchElement.GetHideUncheckedElement(control);
```
