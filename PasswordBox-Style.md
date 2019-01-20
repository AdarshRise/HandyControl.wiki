This just replaces the standard PasswordBox when you drop in the library, nothing fancy to activate it. 

## Usage
```
 <PasswordBox Password="123456"/>
```
To use Attached Properties, you should set Style
```
<PasswordBox Password="123456" Style="{StaticResource PasswordBoxExtend}"/>

```
you can use **InfoElement** Attached Property, For more information about **InfoElement**, see [here](InfoElement-Attach)

```
<PasswordBox controls:InfoElement.TitleWidth="140" controls:InfoElement.Placeholder="Please Enter Content" controls:InfoElement.TitleAlignment="Left" controls:InfoElement.Title="Title Demo" controls:InfoElement.Necessary="True" Style="{StaticResource PasswordBoxExtend}"/>

```

### PasswordBox includes the following styles
* * **PasswordBoxExtend**

***

![](https://github.com/HandyOrg/HandyControl/blob/master/Resources/PasswordBox.jpg)