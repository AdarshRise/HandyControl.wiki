Rate is a flexible UI component that allows users to intuitively rate by selecting number of items [stars] from a predefined number of items.
# Usage
First add HandyControl refrence
```
xmlns:controls="clr-namespace:HandyControl.Controls;assembly=HandyControl"
```
then in your xaml
```
<controls:Rate Value="2"/>
```
# Properties
### Count
By setting a value you can easily choose number of items the user can rate from.
```
<controls:Rate Value="5" Count="6"/>
```
### DefaultValue
Sets the default value
```
 <controls:Rate DefaultValue="3"/>
```
### AllowHalf
You can give it a half score by enabling it
```
 <controls:Rate AllowHalf="True"/>
```
### AllowClear
By Using it, the rating can not be changed
```
 <controls:Rate AllowClear="False"/>
```
### Icon
You can change the default Icon by this Property, Be careful that you should use geometric images
```
<controls:Rate Icon="{StaticResource LoveGeometry}"/>
```
### ShowText
Displays the score of the selected item
```
<controls:Rate Value="4.5" AllowHalf="True" ShowText="True"/>
```
### Foreground
You can change the brush color of the image
```
<controls:Rate Foreground="{DynamicResource SuccessBrush}"/>
```

***

![](https://github.com/ghost1372/HandyControl/blob/master/Resources/Rate.png)