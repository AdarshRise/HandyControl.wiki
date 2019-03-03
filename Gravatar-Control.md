# Usage
First add HandyControl refrence
```
xmlns:controls="clr-namespace:HandyControl.Controls;assembly=HandyControl"
```
then in your xaml
```
<controls:Gravatar Id="User1"/>

```

# Properties
### Source
you can set image in source but first you should set Style
```
<controls:Gravatar Style="{StaticResource GravatarCircleImg}">
 <Image Source="/HandyControlDemo;component/Resources/Img/Album/2.jpg"/>
</controls:Gravatar>

```
***

![](https://github.com/HandyOrg/HandyControl/blob/master/Resources/Gravatar.gif)