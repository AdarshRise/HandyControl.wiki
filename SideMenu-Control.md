SideMenu is Menu that provides navigation for your app.

# Usage
First add HandyControl refrence
```
xmlns:controls="clr-namespace:HandyControl.Controls;assembly=HandyControl"
```
then in your xaml
```
<controls:SideMenu>
<controls:SideMenuItem Header="Overview">
            <controls:SideMenuItem.Icon>
                <Image Source="/HandyControlDemo;component/Resources/Img/DevOps/DevOps-Overview.png" Width="24" Height="24"/>
            </controls:SideMenuItem.Icon>
            <controls:SideMenuItem Header="Summary">
                <controls:SideMenuItem.Icon>
                    <TextBlock Text="&#xf2cb;" Style="{StaticResource TextBlockFabricIcons}"/>
                </controls:SideMenuItem.Icon>
            </controls:SideMenuItem>
            <controls:SideMenuItem Header="Dashboards">
                <controls:SideMenuItem.Icon>
                    <TextBlock Text="&#xf246;" Style="{StaticResource TextBlockFabricIcons}"/>
                </controls:SideMenuItem.Icon>
            </controls:SideMenuItem>
        </controls:SideMenuItem>

<controls:SideMenuItem Header="Test Plans">
            <controls:SideMenuItem.Icon>
                <Image Source="/HandyControlDemo;component/Resources/Img/DevOps/DevOps-TestPlans.png" Width="24" Height="24"/>
            </controls:SideMenuItem.Icon>
            <controls:SideMenuItem Header="Test Plans">
                <controls:SideMenuItem.Icon>
                    <TextBlock Text="&#xf3ab;" Style="{StaticResource TextBlockFabricIcons}"/>
                </controls:SideMenuItem.Icon>
            </controls:SideMenuItem>
        </controls:SideMenuItem>
</controls:SideMenu>
```
# Properties
### ExpandMode
You can specify that all menus are open or just an open category
* #### ShowOne
* #### ShowAll
* #### Accordion
* #### Freedom

***

![](https://github.com/HandyOrg/HandyControl/blob/master/Resources/SideMenu.png)