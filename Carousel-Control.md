Carousel control allows you to display the Data in a proper way and navigate between them.

# Usage
First add HandyControl refrence
```
xmlns:controls="clr-namespace:HandyControl.Controls;assembly=HandyControl"
```
then in your xaml
```
<controls:Carousel>
            <Image Source="/HandyControlDemo;component/Resources/Img/1.jpg"/>
            <Image Source="/HandyControlDemo;component/Resources/Img/2.jpg"/>
            <Grid Width="600">
                <Image Source="/HandyControlDemo;component/Resources/Img/3.jpg"/>
                <TextBlock Text="示例文本" Style="{StaticResource TextBlockDefault}"/>
            </Grid>
            <Image Source="/HandyControlDemo;component/Resources/Img/4.jpg"/>
            <Image Source="/HandyControlDemo;component/Resources/Img/5.jpg"/>
        </controls:Carousel>
```
# Properties
### AutoRun
Enabling it will automatically change the pages
```
 <controls:Carousel AutoRun="True"/>
```
***
![](https://github.com/ghost1372/HandyControl/blob/master/Resources/Carousel.gif)