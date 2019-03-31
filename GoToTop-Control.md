GoToTop allow you to easily scroll back to the top of your Content with One click of the button.

# Usage
First add HandyControl refrence
```
xmlns:controls="clr-namespace:HandyControl.Controls;assembly=HandyControl"
```
then in your xaml
```
<controls:ScrollViewer Name="ScrollViewerDemo" IsEnableInertia="True">
            <Border Height="2000" Margin="8,0">
                <Border.Background>
                    <LinearGradientBrush EndPoint="0.5,1" StartPoint="0.5,0">
                        <GradientStop Color="White" Offset="0"/>
                        <GradientStop Color="Black" Offset="1"/>
                    </LinearGradientBrush>
                </Border.Background>
            </Border>
        </controls:ScrollViewer>
        <controls:GotoTop Animated="True" AutoHiding="True" AnimationTime="500" Target="{Binding ElementName=ScrollViewerDemo}" HorizontalAlignment="Right" VerticalAlignment="Bottom" Margin="0,0,20,20"/>

```

# Properties
### Animated / AnimationTime
Scroll to top with animation
```
 <controls:GotoTop Animated="True" AnimationTime="500" Target="{Binding ElementName=ScrollViewerDemo}"/>
```
### AutoHiding
Auto hide Button when focus lost
```
 <controls:GotoTop Animated="True" AutoHiding="True" AnimationTime="500" Target="{Binding ElementName=ScrollViewerDemo}"/>
```
***

![](https://github.com/ghost1372/HandyControl/blob/master/Resources/GoToTop.gif)