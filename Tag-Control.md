# Usage
First add HandyControl refrence
```
xmlns:controls="clr-namespace:HandyControl.Controls;assembly=HandyControl"
```
then in your xaml
```
<controls:TagPanel>
<controls:Tag Content="Test"/>
<controls:Tag Content="Test 2"/>
</controls:TagPanel>  
```
# Properties
## TagPanel
### ShowAddButton
You can add new tags using it
```
<controls:TagPanel ShowAddButton="True"/>
```
## Tag
### ShowCloseButton
Tags can be closed using this feature
```
<controls:TagPanel>
<controls:Tag ShowCloseButton="False" Content="Test"/>
<controls:Tag Content="Test 2"/>
</controls:TagPanel>
```
### Content
Tag text
```
<controls:Tag Content="Test"/>
```
### Selectable
You can select tags by this feature
```
<controls:Tag Content="Test" Selectable="True"/>
```
## Tag Includes the following Events
* * **AddTagButtonClick**
***

![](https://github.com/ghost1372/HandyControl/blob/master/Resources/Tag.png)