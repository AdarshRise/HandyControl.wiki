This just replaces the standard ToggleButton when you drop in the library, nothing fancy to activate it. 

## Usage
```
 <ToggleButton IsChecked="True" Content="Default"/>
```
To use Attached Properties, you should set Style
```
<ToggleButton Content="Default" Style="{StaticResource ToggleButtonPrimary}"/>
```
you can use **IconElement**, **StatusSwitchElement**, **IconSwitchElement** Attached Properties, For more information about **IconElement**, **StatusSwitchElement**, **IconSwitchElement**, see [here](IconElement-Attach), [here](StatusSwitchElement-Attach), [here](IconSwitchElement-Attach)

```
<ToggleButton IsChecked="True" Content="Primary" controls:IconElement.Geometry="{StaticResource ClockGeometry}" Style="{StaticResource ToggleButtonPrimary}"/>
```
### ToggleButton includes the following styles
* * **ToggleButtonPrimary**
* * **ToggleButtonSuccess**
* * **ToggleButtonInfo**
* * **ToggleButtonWarning**
* * **ToggleButtonDanger**
* * **ToggleButtonIcon**
* * **ToggleButtonIconPrimary**
* * **ToggleButtonIconSuccess**
* * **ToggleButtonIconInfo**
* * **ToggleButtonIconWarning**
* * **ToggleButtonIconDanger**
* * **ToggleButtonIconTransparent**
* * **ToggleButtonCustom**
* * **ToggleButtonSwitch**
***

![](https://github.com/HandyOrg/HandyControl/blob/master/Resources/ToggleButton.png)