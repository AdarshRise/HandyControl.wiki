The NumericUpDown control is used to increase or decrease a numeric value.

# Usage
First add HandyControl refrence
```
xmlns:controls="clr-namespace:HandyControl.Controls;assembly=HandyControl"
```
then in your xaml
```
<controls:NumericUpDown/>
```

# Properties
### Minimum / Maximum
By specifying a value for Minimum or Maximum you can set the range for legal values.
```
<controls:NumericUpDown Minimum="10" Maximum="100"/>
```
### ShowClearButton
By activating it you can empty the content
```
<controls:NumericUpDown ShowClearButton="True"/>
```
### DecimalPlaces
You can specify the number of decimal places
```
<controls:NumericUpDown DecimalPlaces="3"/>
```
### Attached Properties
To use Attached Properties, you should set Style
```
<controls:NumericUpDown Style="{StaticResource NumericUpDownPlus}"/>
```
if you want to use Placeholder and other features you should use **InfoElement** Attached Property, For more information about **InfoElement**, see [here](InfoElement-Attach)
```
<controls:NumericUpDown controls:InfoElement.TitleWidth="140" controls:InfoElement.Placeholder="Please Enter Content" controls:InfoElement.TitleAlignment="Left" controls:InfoElement.Title="Title" Style="{StaticResource NumericUpDownPlus}" controls:InfoElement.Necessary="True"/>
```

## NumericUpDown includes the following styles
* * **NumericUpDownPlus**
* * **NumericUpDownExtend**
***

![](https://github.com/ghost1372/HandyControl/blob/master/Resources/NumericUpDown.png)