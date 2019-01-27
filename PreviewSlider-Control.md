# Usage
First add HandyControl refrence
```
xmlns:controls="clr-namespace:HandyControl.Controls;assembly=HandyControl"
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

![](https://github.com/ghost1372/HandyControl/blob/master/Resources/PreviewSlider.png)