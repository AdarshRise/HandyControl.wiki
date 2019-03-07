WaveProgressBar Control displays a value in a wave animation.
# Usage
First add HandyControl refrence
```
xmlns:controls="clr-namespace:HandyControl.Controls;assembly=HandyControl"
```
then in your xaml
```
 <controls:WaveProgressBar Value="40"/>
```

# Properties
### ShowText
Displays the current value
```
<controls:WaveProgressBar Value="40" ShowText="False"/>
```
### WaveStroke / WaveThickness
Specifies the thickness and Color of the WaveProgressBar 
```
<controls:WaveProgressBar Value="50" WaveThickness="4" WaveStroke="#FFFF0080"/>
```

### WaveFill
you can use in this way
```
<controls:WaveProgressBar Value="50" Style="{StaticResource ProgressBarSuccessWave}">
                    <controls:WaveProgressBar.WaveFill>
                        <LinearGradientBrush EndPoint="0,1" StartPoint="0,0">
                            <GradientStop Color="#66FF0080" Offset="0"/>
                            <GradientStop Color="#FFFF0080" Offset="1"/>
                        </LinearGradientBrush>
                    </controls:WaveProgressBar.WaveFill>
                </controls:WaveProgressBar>
``` 
### Style
To use Brushes, you should set Style
```
<controls:WaveProgressBar Value="50" Style="{StaticResource ProgressBarSuccessWave}"/>
```
## WaveProgressBar includes the following styles
* * **ProgressBarSuccessWave**
* * **ProgressBarInfoWave**
* * **ProgressBarWarningWave**
* * **ProgressBarDangerWave**
* * **ProgressBarPrimaryWave**
***

![](https://github.com/ghost1372/HandyControl/blob/master/Resources/WaveProgressBar.gif)