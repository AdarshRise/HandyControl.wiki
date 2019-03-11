# Usage
First add HandyControl refrence
```
xmlns:controls="clr-namespace:HandyControl.Controls;assembly=HandyControl"
```
then in your xaml first create a usercontrol like this
```
<Border x:Class="HandyControlDemo.UserControl.TextDialog"
        xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
        xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
        xmlns:langs="clr-namespace:HandyControlDemo.Properties.Langs"
        xmlns:controls="clr-namespace:HandyControl.Controls;assembly=HandyControl"
        xmlns:interactivity="clr-namespace:HandyControl.Interactivity;assembly=HandyControl"
        CornerRadius="10"
        Width="400"
        Height="247"
        Background="{DynamicResource RegionBrush}">
    <Grid>
        <TextBlock Text="PleaseWait"/>
        <Button Width="22" Height="22" Command="interactivity:ControlCommands.Close" Style="{StaticResource ButtonIcon}" Foreground="{DynamicResource PrimaryBrush}" controls:IconElement.Geometry="{StaticResource ErrorGeometry}"/>    
    </Grid>
</Border>
```
now when you want to show a dialog
```
<Button Click="Button_Click"/>
```
and in click event
```
Dialog.Show(new TextDialog());
```
***

![](https://github.com/handyorg/HandyControl/blob/master/Resources/Dialog.png)