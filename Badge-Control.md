Badge Control Renders a badge overlay on a control.


# Usage
First add HandyControl refrence
```
xmlns:controls="clr-namespace:HandyControl.Controls;assembly=HandyControl"
```
then in your xaml
```
<controls:Badge Value="100">
 <Button Content="Comment"/>
</controls:Badge>
```
if you wan to show numbers you must to use **Value** but if you want to show Text you must to use **Text** **propertie**
```
<controls:Badge Text="New">
 <Button Content="Comment"/>
</controls:Badge>
```

# Properties
### BadgeMargin
you can set badge margin in control
```
<controls:Badge Value="100" BadgeMargin="0,-14,-20,0">
  <Button Content="Comment"/>
</controls:Badge>
```
### Status
you can set Status as **Dot** or **Processing** or **Text**
```
<controls:Badge Status="Dot">
  <Button Content="Comment"/>
</controls:Badge>
```

### Style
To use Brushes, you should set Style
```
 <controls:Badge Value="10" Style="{StaticResource BadgeDanger}">
    <TextBox Width="100"/>
 </controls:Badge>
```
## Badge includes the following styles
* * **BadgeSuccess**
* * **BadgeInfo**
* * **BadgeWarning**
* * **BadgeDanger**
* * **BadgePrimary**
***

![](https://github.com/ghost1372/HandyControl/blob/master/Resources/Badge.png)