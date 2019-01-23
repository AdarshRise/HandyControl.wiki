There is just the two style in this library for DateTimePicker, however it does have a attached property for added a ‘clear’ button.

# Usage
First add HandyControl refrence
```
xmlns:controls="clr-namespace:HandyControl.Controls;assembly=HandyControl"
```
then in your xaml
```
<controls:DateTimePicker/>
```

# Properties
### ShowClearButton
By activating it you can empty the content.
```
<controls:DateTimePicker ShowClearButton="True"/>
```

### Attached Properties
for use Attached Properties, you should set Style
```
<controls:DateTimePicker Style="{StaticResource DateTimePickerExtend}"/>
```
### DateTimePicker includes the following styles
* DateTimePickerExtend
* DateTimePickerPlus

 if you want to use Placeholder and other features you should use **InfoElement** Attached Property, For more information about **InfoElement**, see [here](InfoElement-Attach)
```
<controls:DateTimePicker controls:InfoElement.TitleWidth="140" controls:InfoElement.Placeholder="Please Enter Content" controls:InfoElement.TitleAlignment="Left" controls:InfoElement.Title="Title" controls:InfoElement.Necessary="True"/>
```
***

![](https://github.com/ghost1372/HandyControl/blob/master/Resources/DateTimePicker.png)