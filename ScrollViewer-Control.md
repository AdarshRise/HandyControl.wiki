This just replaces the standard ScrollViewer when you drop in the library, nothing fancy to activate it. 

## Usage
First add HandyControl refrence
```
xmlns:controls="https://handyorg.github.io/handycontrol"
```
then in your xaml
```
<controls:ScrollViewer HorizontalScrollBarVisibility="Auto" VerticalScrollBarVisibility="Hidden">
 
</controls:ScrollViewer>
```
# Properties
### Orientation
By using this property, you can use it horizontally or vertically.
```
<controls:ScrollViewer Orientation="Horizontal">
 
</controls:ScrollViewer>
```
## IsEnableInertia
```
<controls:ScrollViewer IsEnableInertia="True">
 
</controls:ScrollViewer>
```

***
![](https://github.com/handyorg/HandyControl/blob/master/Resources/ScrollViewer.png)