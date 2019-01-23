There is just the one style in this library for ComboBox, however it does have a attached property for added a ‘clear’ button.

# Usage
First add HandyControl refrence
```
xmlns:controls="clr-namespace:HandyControl.Controls;assembly=HandyControl"
```
then in your xaml
```
<controls:ComboBox/>
```

# Properties
### ShowClearButton
By activating it you can empty the content.
```
<controls:ComboBox ShowClearButton="True"/>
```

### Attached Properties
You can use Attached Properties, if you want to use Placeholder and other features you should use **InfoElement** Attached Property, For more information about **InfoElement**, see [here](InfoElement-Attach)
```
<controls:ComboBox controls:InfoElement.TitleWidth="140" controls:InfoElement.Placeholder="Please Enter Content" controls:InfoElement.TitleAlignment="Left" controls:InfoElement.Title="Title" controls:InfoElement.Necessary="True"/>
```
***

![](https://github.com/ghost1372/HandyControl/blob/master/Resources/ComboBox.png)