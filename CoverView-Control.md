# Usage
First add HandyControl refrence
```
xmlns:controls="clr-namespace:HandyControl.Controls;assembly=HandyControl"
```
then in your xaml
```
<controls:CoverView>
            <controls:CoverViewItem>
                <controls:CoverViewItem.Header>
                    <Image Source="/HandyControlDemo;component/Resources/Img/Album/1.jpg"/>
                </controls:CoverViewItem.Header>
               <TextBlock Text="Content"/>
            </controls:CoverViewItem>

<controls:CoverViewItem>
                <controls:CoverViewItem.Header>
                    <Image Source="/HandyControlDemo;component/Resources/Img/Album/2.jpg"/>
                </controls:CoverViewItem.Header>
               <TextBlock Text="Content"/>
            </controls:CoverViewItem>
</controls:CoverView>
```
# Properties
### ItemWidth / ItemHeight
Specifies the length and width of the item
```
<controls:CoverView  ItemWidth="160" ItemHeight="160">
            <controls:CoverViewItem>
                <controls:CoverViewItem.Header>
                    <Image Source="/HandyControlDemo;component/Resources/Img/Album/1.jpg"/>
                </controls:CoverViewItem.Header>
               <TextBlock Text="Content"/>
            </controls:CoverViewItem>
</controls:CoverView>
```
### ItemContentHeight
Specifies the length of the opened item
```
<controls:CoverView ItemContentHeight="500"/>
```

### ItemContentHeightFixed
Specifies the length of the opened item
```
<controls:CoverView ItemContentHeightFixed="False"/>
```

## ItemSource
if you want to bind your data to ItemsSource you can do it like this
```
 <controls:CoverView ItemWidth="160" ItemHeight="160" ItemsSource="{Binding DataList}">
            <controls:CoverView.ItemHeaderTemplate>
                <DataTemplate>
                    <Image Source="{Binding ImgPath}"/>
                </DataTemplate>
            </controls:CoverView.ItemHeaderTemplate>
            <controls:CoverView.ItemTemplate>
                <DataTemplate>
                     <TextBlock Text="Content" VerticalAlignment="Center" HorizontalAlignment="Center" Foreground="White"/>
                </DataTemplate>
            </controls:CoverView.ItemTemplate>
        </controls:CoverView>
```
***

![](https://github.com/ghost1372/HandyControl/blob/master/Resources/CoverView.gif)