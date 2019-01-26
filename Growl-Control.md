Growl is the notification UI control.

# Usage
First add HandyControl refrence
```
xmlns:controls="clr-namespace:HandyControl.Controls;assembly=HandyControl"
```
then in your xaml
```
<controls:ScrollViewer VerticalScrollBarVisibility="Hidden" HorizontalAlignment="Right" IsEnableInertia="True" IsPenetrating="True">
 <StackPanel controls:Growl.GrowlParent="True" VerticalAlignment="Top" Margin="0,10,10,10"/>
</controls:ScrollViewer>
```
Now we have to create notifications
```
Growl.Warning(new GrowlInfo { Message = "Check Update"});
```

# Properties
### ShowDateTime
Displays the current date in the Notification
```
Growl.Error(new GrowlInfo { Message = "Not found!", ShowDateTime = false });
```
### CancelStr / ConfirmStr
You can change the text of the confirmation and cancellation buttons
```
Growl.Info(new GrowlInfo {
                        Message = "we found new version",
                        CancelStr = "later",
                        ConfirmStr = "lets do this"
                    });
```
## Growl includes the following styles
* * **Info**
* * **Error**
* * **Warning**
* * **Success**

***

# Handle Confirm or Cancel Event
Use **ActionBeforeClose** property to handle Confirm or Cancel event 
```
Growl.Info(new GrowlInfo {
                        Message = "we found new version",
                        ActionBeforeClose = isConfirm =>
                        {
                            if (isConfirm)
                                MessageBox.Show("Confirmed");
                            else
                                MessageBox.Show("Canceled");
                            return true;
                        }
                    });
```
***

![](https://github.com/ghost1372/HandyControl/blob/master/Resources/Growl.gif)