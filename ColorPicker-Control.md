The ColorPicker is an editor that allows a user to pick a color from predefined color palettes.

# Usage
First add HandyControl refrence
```
xmlns:controls="clr-namespace:HandyControl.Controls;assembly=HandyControl"
```
then in your xaml
```
<controls:ColorPicker/>
```
also you can use it in Code-behind without using xaml
```
var picker = SingleOpenHelper.CreateControl<ColorPicker>();
            var window = new PopupWindow
            {
                PopupElement = picker
            };
            picker.SelectedColorChanged += delegate { window.Close(); };
            picker.Canceled += delegate { window.Close(); };
 window.Show(OpenButton, false);
```
## ColorPicker Includes the following Events
* * **SelectedColorChanged**
* * **Canceled**

***

![](https://github.com/ghost1372/HandyControl/blob/master/Resources/ColorPicker.gif)