ProgressButton is animated progress bar activated by clicking button.

# Usage
First add HandyControl refrence
```
xmlns:controls="clr-namespace:HandyControl.Controls;assembly=HandyControl"
```
then in your xaml
```
<controls:ProgressButton Progress="0" Content="Upload"/>
```
or you can bind progress and content
```
<controls:ProgressButton IsChecked="{Binding IsUploading,Mode=TwoWay}" Progress="{Binding Progress}" Content="{Binding IsChecked,RelativeSource={RelativeSource Self},Converter={StaticResource Boolean2StrConverter},ConverterParameter={x:Static langs:Lang.UploadStr}}"/>
``` 
### Styles
To use Brushes, you should set Style
```
<controls:ProgressButton Style="{StaticResource ProgressButtonSuccess}"/>
```
## ProgressButton includes the following styles
* * **ProgressButtonPrimary**
* * **ProgressButtonSuccess**
* * **ProgressButtonInfo**
* * **ProgressButtonWarning**
* * **ProgressButtonDanger**
***

![](https://github.com/ghost1372/HandyControl/blob/master/Resources/ProgressButton.png)