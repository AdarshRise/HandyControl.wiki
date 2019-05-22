# Usage
First add HandyControl refrence
```
xmlns:controls="https://handyorg.github.io/handycontrol"
```
then in your xaml
```
<controls:Transfer ItemsSource="{Binding DataList}">
            <controls:Transfer.ItemTemplate>
                <DataTemplate>
                    <TextBlock Text="{Binding Name}"/>
                </DataTemplate>
            </controls:Transfer.ItemTemplate>
        </controls:Transfer>
```
***

![](https://github.com/ghost1372/HandyControl/blob/master/Resources/Transfer.png)