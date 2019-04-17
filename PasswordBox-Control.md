PasswordBox is a control used for easily entering and handling passwords. It is essential to use this control whenever a user is prompted to enter a password.

# Usage
First add HandyControl refrence
```
xmlns:controls="clr-namespace:HandyControl.Controls;assembly=HandyControl"
```
then in your xaml
```
<controls:PasswordBox Password="123456"/>
```

# Properties
### ShowEyeButton
By activating it you can see the content.
```
<controls:PasswordBox ShowEyeButton="True"/>
```
### ShowClearButton
By activating it you can empty the content.
```
<controls:PasswordBox ShowClearButton="True"/>
```

### Attached Properties
You can use Attached Properties, if you want to use Placeholder and other features you should use **InfoElement** Attached Property, For more information about **InfoElement**, see [here](InfoElement-Attach)
```
<controls:PasswordBox Password="123456" controls:InfoElement.TitleWidth="140" controls:InfoElement.Placeholder="Please Enter Content" controls:InfoElement.TitleAlignment="Left" controls:InfoElement.Title="Title" controls:InfoElement.Necessary="True"/>
```
***

![](https://github.com/HandyOrg/HandyControl/blob/master/Resources/PasswordBox.jpg)