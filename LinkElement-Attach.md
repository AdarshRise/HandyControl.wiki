An attached property is intended to be used as a type of global property that is settable on any object. 

LinkElement Contains 

<table>
<tr>
<td><b>Property</b></td>
<td><b>Description</b></td>
</tr>
<tr>
<td>Link</td>
<td>Gets or sets Link Address</td>
</tr>
</table>

## Usage in Xaml
First add HandyControl NameSpace
```
xmlns:controls="clr-namespace:HandyControl.Controls;assembly=HandyControl"
```
Now
```
<controls:Shield controls:LinkElement.Link="https://github.com"/>
```

## Usage in Code-Behind
First add HandyControl Using
```
using HandyControl.Controls
```
Then
```
LinkElement.SetLink(control, "https://github.com");

```
also you can get property value
```
LinkElement.GetLink(control);
```
