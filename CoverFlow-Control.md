# Usage
First add HandyControl refrence
```
xmlns:controls="clr-namespace:HandyControl.Controls;assembly=HandyControl"
```
then in your xaml
```
 <controls:CoverFlow x:Name="CoverFlowMain" Width="500" Height="300"/>
```
now in your Code-behind
```
CoverFlowMain.AddRange(new List<Uri>
            {
                new Uri(@"pack://application:,,,/Resources/Img/Album/1.jpg"),
                new Uri(@"pack://application:,,,/Resources/Img/Album/2.jpg"),
                new Uri(@"pack://application:,,,/Resources/Img/Album/3.jpg"),
                new Uri(@"pack://application:,,,/Resources/Img/Album/4.jpg"),
                new Uri(@"pack://application:,,,/Resources/Img/Album/5.jpg"),
                new Uri(@"pack://application:,,,/Resources/Img/Album/6.jpg"),
                new Uri(@"pack://application:,,,/Resources/Img/Album/7.jpg"),
                new Uri(@"pack://application:,,,/Resources/Img/Album/8.jpg"),
                new Uri(@"pack://application:,,,/Resources/Img/Album/9.jpg"),
                new Uri(@"pack://application:,,,/Resources/Img/Album/10.jpg")
            });
            CoverFlowMain.JumpTo(2);
```
***

![](https://github.com/ghost1372/HandyControl/blob/master/Resources/CoverFlow.gif)