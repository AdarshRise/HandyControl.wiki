With ImageBrowser control, you can display your own images, including features like zoom and rotation...

# Usage
First add HandyControl refrence
```
xmlns:controls="clr-namespace:HandyControl.Controls;assembly=HandyControl"
```
then in your xaml
```
<controls:ImageViewer Background="{DynamicResource BackgroundBrush}" ImageSource="/HandyControlDemo;component/Resources/Img/1.jpg"/>
```
also you can use it in Code-Behind without using xaml
```
new ImageBrowser(new Uri("pack://application:,,,/Resources/Img/1.jpg")).Show();
```

***

![](https://github.com/ghost1372/HandyControl/blob/master/Resources/ImageBrowser.gif)