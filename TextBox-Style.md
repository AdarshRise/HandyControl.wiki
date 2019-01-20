This just replaces the standard TextBox when you drop in the library, nothing fancy to activate it. 

## Usage
```
<TextBox Text="Content"/>
```
To use Attached Properties, you should set Style
```
<TextBox Style="{StaticResource TextBoxExtend}" Text="Content"/>
```
if you want to use Placeholder and other features you should use **InfoElement** Attached Property, For more information about **InfoElement**, see [here](InfoElement-Attach)

```
<TextBox controls:InfoElement.TitleWidth="140" controls:InfoElement.Placeholder="Please Enter Content}" controls:InfoElement.TitleAlignment="Left" controls:InfoElement.Title="Title" controls:InfoElement.Necessary="True" Style="{StaticResource TextBoxExtend}"/>

```
### TextBox includes the following styles
* * **TextBoxExtend**

***

![](https://github.com/HandyOrg/HandyControl/blob/master/Resources/TextBox.png)