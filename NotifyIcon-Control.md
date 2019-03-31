This is an alternative implementation of a NotifyIcon (system tray icon) for the WPF platform.

# Usage
First add HandyControl refrence
```
xmlns:controls="clr-namespace:HandyControl.Controls;assembly=HandyControl"
```
then in your xaml
```
  <controls:NotifyIcon Text="HandyControl" IsBlink="{Binding ContextMenuIsBlink}" Visibility="True">
                <controls:NotifyIcon.ContextMenu>
                    <ContextMenu>
                        <MenuItem Command="interactivity:ControlCommands.PushMainWindow2Top" Header="OpenPanel"/>
                        <MenuItem Command="interactivity:ControlCommands.ShutdownApp" Header="Exit"/>
                    </ContextMenu>
                </controls:NotifyIcon.ContextMenu>
                <i:Interaction.Triggers>
                    <i:EventTrigger EventName="Click">
                        <command:EventToCommand Command="interactivity:ControlCommands.PushMainWindow2Top"/>
                    </i:EventTrigger>
                    <i:EventTrigger EventName="MouseDoubleClick">
                        <command:EventToCommand Command="{Binding MouseCmd}" CommandParameter="MouseDoubleClick"/>
                    </i:EventTrigger>
                </i:Interaction.Triggers>
            </controls:NotifyIcon>
```
or you can use like this
```
<controls:NotifyIcon x:Name="NotifyIconContextContent" Text="HandyControl" IsBlink="{Binding ContextContentIsBlink}" Visibility="True" Icon="/HandyControlDemo;component/Resources/Img/icon-white.ico">
                <controls:NotifyIcon.ContextContent>
                    <Border CornerRadius="4" Margin="10" Background="White" Effect="{StaticResource EffectShadow2}">
                        <StackPanel VerticalAlignment="Center" Margin="16">
                            <Path Width="100" Height="100" Fill="#f06632" Data="{StaticResource LogoGeometry}"/>
                            <StackPanel Margin="0,16,0,0" HorizontalAlignment="Center" Orientation="Horizontal">
                                <Button Click="ButtonPush_OnClick"  Command="interactivity:ControlCommands.PushMainWindow2Top" MinWidth="100" Content="OpenPanel"/>
                                <Button Command="interactivity:ControlCommands.ShutdownApp" Margin="16,0,0,0" MinWidth="100" Style="{StaticResource ButtonPrimary}" Content="Exit"/>
                            </StackPanel>
                        </StackPanel>
                    </Border>
                </controls:NotifyIcon.ContextContent>
                <i:Interaction.Triggers>
                    <i:EventTrigger EventName="Click">
                        <command:EventToCommand Command="interactivity:ControlCommands.PushMainWindow2Top"/>
                    </i:EventTrigger>
                    <i:EventTrigger EventName="MouseDoubleClick">
                        <command:EventToCommand Command="{Binding MouseCmd}" CommandParameter="MouseDoubleClick"/>
                    </i:EventTrigger>
                </i:Interaction.Triggers>
            </controls:NotifyIcon>
```
you can use ```interactivity:ControlCommands``` for exit app or open it. or you can use event instead of it.
```
private void ButtonPush_OnClick(object sender, RoutedEventArgs e) => NotifyIconContextContent.CloseContextControl();
```
# Properties
### IsBlink
By setting IsBlink to True, The application icon starts blinking

***

![](https://github.com/ghost1372/HandyControl/blob/master/Resources/NotifyIcon.png)