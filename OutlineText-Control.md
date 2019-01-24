With OutlineText control, you can create styled text.

## Usage
First add HandyControl refrence
```
xmlns:controls="clr-namespace:HandyControl.Controls;assembly=HandyControl"
```
then in your xaml
```
<controls:OutlineText Text="Content"/>
```
To use brushes, you should set **Stroke** and **Fill**
```
<controls:OutlineText StrokeThickness="4" Fill="{DynamicResource PrimaryBrush}" Stroke="{DynamicResource DangerBrush}" Text="Text"/>
```
### Fill
The color that fills in the text

### Stroke
The color that fills the border of the text
***

![](https://github.com/HandyOrg/HandyControl/blob/master/Resources/OutlineText.png)