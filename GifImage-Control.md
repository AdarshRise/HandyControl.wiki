With GifImage control you can display GIF Animations.

# Usage
First add HandyControl refrence
```
xmlns:controls="clr-namespace:HandyControl.Controls;assembly=HandyControl"
```
then in your xaml
```
 <controls:GifImage  Width="400" Height="300">
               <controls:GifImage.Source>
                <BitmapImage UriSource="/HandyControlDemo;component/Resources/Img/car_chase.gif"/>
               </controls:GifImage.Source>
           </controls:GifImage>
```
***
![](https://github.com/ghost1372/HandyControl/blob/master/Resources/GifImage.gif)