There is just the one style in this library for TextBox, however it does have some attached property for added a ‘clear’ button or Text Type.

# Usage
First add HandyControl refrence
```
xmlns:controls="clr-namespace:HandyControl.Controls;assembly=HandyControl"
```
then in your xaml
```
<controls:TextBox/>
```

# Properties
### ShowClearButton
By activating it you can empty the content.
```
<controls:TextBox ShowClearButton="True"/>
```
### TextType
By specifying it, you can control the input text
```
 <controls:TextBox TextType="Mail"/>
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
You can use Attached Properties, if you want to use Placeholder and other features you should use **InfoElement** Attached Property, For more information about **InfoElement**, see [here](InfoElement-Attach)
```
<controls:TextBox controls:InfoElement.TitleWidth="140" controls:InfoElement.Placeholder="Please Enter Content" controls:InfoElement.TitleAlignment="Left" controls:InfoElement.Title="Title" controls:InfoElement.Necessary="True"/>
```
***

![](https://github.com/ghost1372/HandyControl/blob/master/Resources/TextBox.png)