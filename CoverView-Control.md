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

***

![](https://github.com/ghost1372/HandyControl/blob/master/Resources/CoverView.gif)