# Usage
First add HandyControl refrence
```
xmlns:controls="https://handyorg.github.io/handycontrol"
```
then in your xaml
```
<controls:PreviewSlider Value="500" Maximum="1000"/>
```
if you want to show value, you should use **PreviewContent** like this
```
<controls:PreviewSlider Name="PreviewSlider" Value="500" Maximum="1000">
            <controls:PreviewSlider.PreviewContent>
                <Label Style="{StaticResource LabelPrimary}" Content="{Binding PreviewPosition,ElementName=PreviewSlider}" ContentStringFormat="{}{0:#0.0}"/>
            </controls:PreviewSlider.PreviewContent>
        </controls:PreviewSlider>
```
***

![](https://github.com/handyorg/HandyControl/blob/master/Resources/PreviewSlider.gif)