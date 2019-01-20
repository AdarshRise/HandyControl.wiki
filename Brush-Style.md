There are various brushes available in dark and light colors
* **PrimaryBrush**
* **DarkPrimaryBrush**
* **DangerBrush**
* **DarkDangerBrush**
* **WarningBrush**
* **DarkWarningBrush**
* **InfoBrush**
* **DarkInfoBrush**
* **SuccessBrush**
* **DarkSuccessBrush**
* **AccentBrush**
* **DarkAccentBrush**
* **PrimaryTextBrush**
* **SecondaryTextBrush**
* **ThirdlyTextBrush**
* **ReverseTextBrush**
* **TextIconBrush**
* **BorderBrush**
* **SecondaryBorderBrush**
* **BackgroundBrush**
* **RegionBrush**
* **SecondaryRegionBrush**
* **ThirdlyRegionBrush**
* **TitleBrush**
* **DefaultBrush**
* **DarkDefaultBrush**
* **DarkMaskBrush**
* **DarkOpacityBrush**

## Usage
you can use brush in ```Background``` or any other property that use brush
```
<Label Content="DarkPrimaryBrush" Background="{DynamicResource DarkPrimaryBrush}" Foreground="White"/>
<Label Content="DangerBrush" Style="{StaticResource LabelDanger}"/>
```
To automatically change the brushes by changing the application's theme You should use ```DynamicResource``` in ```Background``` otherwise you can use ```StaticResources```

***

![](https://github.com/ghost1372/HandyControl/blob/master/Resources/Brush.png)