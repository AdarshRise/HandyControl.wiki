# Usage
First add HandyControl refrence
```
xmlns:controls="clr-namespace:HandyControl.Controls;assembly=HandyControl"
```
then in your xaml
```
<controls:SearchBar/>
```
# Properties
### IsRealTime
By Using it you can search when you type in realtime, without need to click on search button or hit enter.
```
<controls:SearchBar IsRealTime="True"/>
```
### ShowClearButton
By Using it you can empty the content.
```
<controls:SearchBar ShowClearButton="True"/>
```
### TextType
By specifying it, you can control the input text
```
 <controls:SearchBar TextType="Mail"/>
```
Here are some different inputs that we have considered
* Mail
* Chinese
* Common
* Digits
* Double
* Int
* NDouble
* NInt
* NnDouble
* NnInt
* NpDouble
* NpInt
* Number
* PDouble
* PInt
* Phone
* Url

### Attached Properties
To use Attached Properties, you should set Style
```
<controls:SearchBar Style="{StaticResource SearchBarExtend}"/>
```
if you want to use Placeholder and other features you should use **InfoElement** Attached Property, For more information about **InfoElement**, see [here](InfoElement-Attach)
```
 <controls:SearchBar controls:InfoElement.TitleWidth="140" controls:InfoElement.Placeholder="Please Enter Content" controls:InfoElement.TitleAlignment="Left" controls:InfoElement.Title="Title" Style="{StaticResource SearchBarPlus}" controls:InfoElement.Necessary="True"/>
```
***

## SearchBar includes the following styles
* * **SearchBarPlus**
* * **SearchBarExtend**

## SearchBar Includes the following Events
* * **SearchStarted**
***
![](https://github.com/ghost1372/HandyControl/blob/master/Resources/SearchBar.png)