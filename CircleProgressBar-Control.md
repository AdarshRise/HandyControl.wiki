CircleProgressBar Control displays a value in a certain range using a cicular sector that grows clockwise until it becomes a full ring.

# Usage
First add HandyControl refrence
```
xmlns:controls="clr-namespace:HandyControl.Controls;assembly=HandyControl"
```
then in your xaml
```
 <controls:CircleProgressBar Value="50"/>
```

# Properties
### ShowText
Displays the current value
```
<controls:CircleProgressBar Value="50" ShowText="False"/>
```
### ArcThickness
Specifies the thickness of the CirculeProgressBar
```
<controls:CircleProgressBar Value="50" ArcThickness="2"/>
```
### Style
To use Brushes, you should set Style
```
<controls:CircleProgressBar Value="50" Style="{StaticResource ProgressBarSuccessCircle}"/>
```
## CircleProgressBar includes the following styles
* * **ProgressBarSuccessCircle**
* * **ProgressBarInfoCircle**
* * **ProgressBarWarningCircle**
* * **ProgressBarDangerCircle**
***

![](https://github.com/ghost1372/HandyControl/blob/master/Resources/CircleProgressBar.png)