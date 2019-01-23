There is just the one style in this library for DatePicker , however it does have a attached property for added a ‘clear’ button.

# Usage
First add HandyControl refrence
```
xmlns:controls="clr-namespace:HandyControl.Controls;assembly=HandyControl"
```
then in your xaml
```
<controls:DatePicker/>
```

# Properties
### ShowClearButton
By activating it you can empty the content.
```
<controls:DatePicker ShowClearButton="True"/>
```

### Attached Properties
You can use Attached Properties, if you want to use Placeholder and other features you should use **InfoElement** Attached Property, For more information about **InfoElement**, see [here](InfoElement-Attach)
```
<controls:DatePicker controls:InfoElement.TitleWidth="140" controls:InfoElement.Placeholder="Please Enter Content" controls:InfoElement.TitleAlignment="Left" controls:InfoElement.Title="Title" controls:InfoElement.Necessary="True"/>
```
***

![](https://github.com/ghost1372/HandyControl/blob/master/Resources/DatePicker.png)