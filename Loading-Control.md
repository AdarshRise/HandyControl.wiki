Loading Control makes it easy to let the user know when an application is busy.
There are currently 2 types of loading controls
### * LoadingLine
### * LoadingCircle

# Usage
First add HandyControl refrence
```
xmlns:controls="clr-namespace:HandyControl.Controls;assembly=HandyControl"
```
then in your xaml
```
 <controls:LoadingLine/>
```

# Properties
### Foreground / Background
you can change brushes in foreground and background
```
<controls:LoadingLine Foreground="BlueViolet" Background="{DynamicResource PrimaryBrush}"/>
```
Also, each control contains a number of styles
```
<controls:LoadingLine Style="{StaticResource LoadingLineLarge}"/>
```
## LoadingLine includes the following styles
* * **LoadingLineLarge**
* * **LoadingLineLargeLight**
* * **LoadingLineLight**

## LoadingCircle includes the following styles
* * **LoadingCircleLarge**
* * **LoadingCircleLargeLight**
* * **LoadingCircleLight**

***

![](https://github.com/ghost1372/HandyControl/blob/master/Resources/Loading.gif)