Shield is Concise, consistent, and legible badges.

# Usage
First add HandyControl refrence
```
xmlns:controls="clr-namespace:HandyControl.Controls;assembly=HandyControl"
```
then in your xaml
```
<controls:Shield Subject=".net" Status=">=4.0" Color="#1182c3"/>
```
# Properties
### Subject
Specifies the Subject of Shield

### Status
Specifies the Status of Shield

### Color
Specifies the color of the shield Status

### Command
By Using it, The command executes by clicking on the shield

### Attached Properties
you can use Attached Properties
if you want to use Link, you should use **LinkElement** Attached Property, For more information about **LinkElement**, see [here](LinkElement-Attach)

first add this refrence
```
xmlns:interactivity="clr-namespace:HandyControl.Interactivity;assembly=HandyControl"
```
then
```
<controls:Shield Subject="chat" Status="on gitter" Color="#4eb899" Command="interactivity:ControlCommands.OpenLink" controls:LinkElement.Link="https://github.com"/>

```
***

![](https://github.com/ghost1372/HandyControl/blob/master/Resources/Shield.png)