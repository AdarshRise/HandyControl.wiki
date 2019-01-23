An attached property is intended to be used as a type of global property that is settable on any object. 

PasswordBoxMonitor Contains 

<table>
<tr>
<td><b>Property</b></td>
<td><b>Description</b></td>
</tr>
<tr>
<td>PasswordLength</td>
<td>Gets or sets Lenght of Characters</td>
</tr>
<tr>
<td>IsMonitoring</td>
<td>Gets or sets IsMonitoring</td>
</tr>
</table>

## Usage in Xaml
First add HandyControl NameSpace
```
xmlns:controls="clr-namespace:HandyControl.Controls;assembly=HandyControl"
```
Now
```
<PasswordBox controls:PasswordBoxMonitor.PasswordLength="10" controls:PasswordBoxMonitor.IsMonitoring="True"/>

```

## Usage in Code-Behind
First add HandyControl Using
```
using HandyControl.Controls
```
Then
```
PasswordBoxMonitor.SetPasswordLength(control, 10);
PasswordBoxMonitor.IsMonitoring(control, True);
```
also you can get property value
```
PasswordBoxMonitor.GetPasswordLength(control);
```
