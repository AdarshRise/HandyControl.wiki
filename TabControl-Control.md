The TabControl represents a TabControl that offers a different navigation style than the standard TabControl to reach the extra tabs.

# Usage
First add HandyControl refrence
```
xmlns:controls="clr-namespace:HandyControl.Controls;assembly=HandyControl"
```
then in your xaml
```
<controls:TabControl>
                    <controls:TabItem Header="TabItem1">
                        <Grid Background="White"/>
                    </controls:TabItem>
                    <controls:TabItem Header="TabItem2">
                        <Grid Background="{DynamicResource DarkDangerBrush}"/>
                    </controls:TabItem>
                    <controls:TabItem Header="TabItem3" IsSelected="True">
                        <Grid Background="{DynamicResource PrimaryBrush}"/>
                    </controls:TabItem>
                </controls:TabControl>
```
# Properties
### IsEnableTabFill
By Using it you can fit the tab in the entire content
```
<controls:TabControl IsEnableTabFill="True"/>
```
### ShowCloseButton
By Using this property, tabs have the ability to close
```
<controls:TabControl ShowCloseButton="True"/>
```
### IsDraggable
With this property, you can drag and drop tabs with the mouse
```
<controls:TabControl IsDraggable="True"/>
```
### IsEnableAnimation
With this property, you can enable or disable animation when Displaying tab content, opening and closing tabs. 
```
<controls:TabControl IsEnableAnimation="False"/>
```
### IsScrollable
With this property, you can enable or disable scrollable tabs 
```
<controls:TabControl IsScrollable="True"/>
```

### ShowOverflowButton
show tabs in a list
```
<controls:TabControl ShowOverflowButton="True"/>
```

### ShowScrollButton
show or hide scroll button
```
<controls:TabControl ShowScrollButton="True"/>
```
***

![](https://github.com/HandyOrg/HandyControl/blob/master/Resources/TabControl.gif)