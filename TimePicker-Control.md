TimePicker is a convenient way to get rid of boring time parsing and data validation. TimePicker is easy and simple, but yet essential way to improve end-user experience.

# Usage
First add HandyControl refrence
```
xmlns:controls="clr-namespace:HandyControl.Controls;assembly=HandyControl"
```
then in your xaml
```
<controls:TimePicker/>
```
## ListClock
you can use another design for clock like list
```
<controls:TimePicker Style="{StaticResource TimePickerPlus}">
    <controls:TimePicker.Clock>
        <controls:ListClock/>
    </controls:TimePicker.Clock>
</controls:TimePicker>
```
# Properties
### ShowClearButton
By activating it you can empty the content.
```
<controls:TimePicker ShowClearButton="True"/>
```

### Attached Properties
for use Attached Properties, you should set Style
```
<controls:TimePicker Style="{StaticResource TimePickerExtend}"/>
```
### TimePicker includes the following styles
* TimePickerExtend
* TimePickerPlus

 if you want to use Placeholder and other features you should use **InfoElement** Attached Property, For more information about **InfoElement**, see [here](InfoElement-Attach)
```
<controls:TimePicker controls:InfoElement.TitleWidth="140" controls:InfoElement.Placeholder="Please Enter Content" controls:InfoElement.TitleAlignment="Left" controls:InfoElement.Title="Title" controls:InfoElement.Necessary="True"/>
```
***

![](https://github.com/handyorg/HandyControl/blob/master/Resources/TimePicker.jpg)