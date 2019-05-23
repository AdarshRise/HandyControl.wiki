To use the Window Control, you need to change Window to **BlurWindow** and set Style to **WindowWin10** or **WindowBlur** in your main window ([For more information about themes, see here](https://github.com/ghost1372/HandyControl/wiki/Themes-Usage-Instructions))
```
<controls:BlurWindow 
  Style={StaticResources WindowWin10}
...
```
***

![](https://github.com/ghost1372/HandyControl/blob/master/Resources/BlurWindow.png)

***

# Shortcut
you should use **GlobalShortcut.KeyBindings**
```
  <controls:GlobalShortcut.KeyBindings>
        <KeyBinding Modifiers="Control+Alt" Key="E" Command="{Binding GlobalShortcutErrorCmd}"/>
        <KeyBinding Modifiers="Control+Alt" Key="I" Command="{Binding Main.GlobalShortcutInfoCmd, Source={StaticResource Locator}}"/>
    </controls:GlobalShortcut.KeyBindings>
```
# Menu
If you want to use menus in the title bar, you should use **NonClientAreaContent** property
```
<controls:Window.NonClientAreaContent>
  <StackPanel VerticalAlignment="Stretch" Orientation="Horizontal">
        <Button Content="About" Style="{StaticResource ButtonCustom}"/>
        <Button Content="Help" Style="{StaticResource ButtonCustom}"/>
        <Menu>
            <MenuItem Header="Repository">
                <MenuItem Header="GitHub"/>
            </MenuItem>
        </Menu>
   </StackPanel>
</controls:Window.NonClientAreaContent>
```
# Properties
### NonClientAreaBackground
Specifies the title bar background
```
NonClientAreaBackground="{StaticResource DangerBrush}"
```
### OtherButtonHoverBackground
Specifies the Maximize and Minimize Buttons background when mouse hover it.
```
OtherButtonHoverBackground="{StaticResource DangerBrush}"
```
### OtherButtonHoverForeground
Specifies the Maximize and Minimize Buttons foreground when mouse hover it.
```
OtherButtonHoverForeground="{StaticResource DangerBrush}"
```
### OtherButtonBackground
Specifies the Maximize and Minimize Buttons background.

```
OtherButtonBackground="{StaticResource DangerBrush}"

```
### OtherButtonForeground
Specifies the Maximize and Minimize Buttons foreground.
```
OtherButtonForeground="{StaticResource DangerBrush}"
```
### NonClientAreaContent
You can put any objects or text in the title bar
```
NonClientAreaContent = "Github"
```
If you want to put objects, you should use it in this way
```
<controls:Window.NonClientAreaContent>
  <!-- Put your objects here -->
</controls:Window.NonClientAreaContent>
```

### NonClientAreaForeground
Specifies the title bar foreground.
```
NonClientAreaForeground = "{StaticResource DangerBrush}"
```
### NonClientAreaHeight
Specifies the title bar Height.
```
NonClientAreaHeight= "30"
```
### CloseButtonBackground
Specifies the Close Button Background.
```
CloseButtonBackground= "{StaticResource DangerBrush}"
```
### CloseButtonForeground
Specifies the Close Button Foreground.
```
CloseButtonForeground= "{StaticResource DangerBrush}"
```
### CloseButtonHoverBackground
Specifies the Close Button Background when mouse hover it.
```
CloseButtonHoverBackground= "{StaticResource DangerBrush}"
```
### CloseButtonHoverForeground
Specifies the Close Button Foreground when mouse hover it.
```
CloseButtonHoverForeground= "{StaticResource DangerBrush}"
```
### ShowNonClientArea
Specifies whether to display the title bar or not.
```
ShowNonClientArea= "False"
```
### ShowTitle
Specifies whether to display the program title in the title bar.
```
ShowTitle= "True"
```
### 
***

![](https://github.com/ghost1372/HandyControl/blob/master/Resources/DarkTheme.png)