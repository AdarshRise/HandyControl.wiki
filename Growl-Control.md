Growl control can be used when you want to arrange notification information from top to bottom in the right area of the window.

# Usage
First add HandyControl refrence
```
xmlns:controls="clr-namespace:HandyControl.Controls;assembly=HandyControl"
```
then in your xaml Add a StackPanel container to the right side of the specified window
```
<controls:ScrollViewer VerticalScrollBarVisibility="Hidden" HorizontalAlignment="Right" IsEnableInertia="True" IsPenetrating="True">
 <StackPanel controls:Growl.GrowlParent="True" VerticalAlignment="Top" Margin="0,10,10,10"/>
</controls:ScrollViewer>
```
Call Growl the relevant interface to display the specified message
```
Growl.Warning(new GrowlInfo { Message = "Check Update"});
```
or
```
Growl.Success("Updated！");
```
## Display information notifications in any container
give the StackPanel container a message tag: SuccessMsg
```
< ScrollViewer  VerticalScrollBarVisibility = "Hidden"  HorizontalAlignment = "Right" > 
< StackPanel controls:Growl.Token = "SuccessMsg" VerticalAlignment = "Top" Margin = "0,10,10,10" />
 </ ScrollViewer >
```
Use the message tag: SuccessMsg, and call Growl the relevant interface to display the specified message
```
Growl.Success("Updated！", "SuccessMsg");
```
# Properties

### WaitTime
Waiting for automatic shutdown time

### StaysOpen
Keep open

### IconKey
Icon key name	

### IconBrushKey
Icon brush key name	

### ShowCloseButton
Whether to display the close button	

### Token
Message tag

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