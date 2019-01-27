With CompareSlider control, you can compare 2 objects.

CompareSlider control consists of 2 parts
### * SourceContent
### * TargetContent

In each of these content, we must specify the object.

# Usage
First add HandyControl refrence
```
xmlns:controls="clr-namespace:HandyControl.Controls;assembly=HandyControl"
```
then in your xaml
```
<controls:CompareSlider>
                    <controls:CompareSlider.TargetContent>
                        <Button Content="HandyControl" Style="{StaticResource ButtonWarning}" Width="140"/>
                    </controls:CompareSlider.TargetContent>
                    <controls:CompareSlider.SourceContent>
                        <Button Content="Github" Style="{StaticResource ButtonSuccess}" Width="140"/>
                    </controls:CompareSlider.SourceContent>
                </controls:CompareSlider>
```
# Properties
### Value
Use this option to move the comparison location
```
<controls:CompareSlider Value="5"/>
```
### Orientation
By using this property, you can use it horizontally or vertically.

```
<controls:CompareSlider Orientation="Vertical"/>
```
***
![](https://github.com/ghost1372/HandyControl/blob/master/Resources/CompareSlider-h.gif)
![](https://github.com/ghost1372/HandyControl/blob/master/Resources/CompareSlider-v.gif)