# This page will be updated
### Added Support **Content** to **ToggleButtonSwitch** style
```
<ToggleButton Style="{StaticResource ToggleButtonSwitch}" Content="Add To Startup"/>
```

***
### Added Persian and IranNationalCode to TextBox **TextType**
```
<hc:TextBox TextType="Persian"/>
<hc:TextBox TextType="IranNationalCode"/>
```

***
### Added RegistryHelper class for working with Registry

Add Key [value can be everything (bool, int, string,...), default HKEYType is CurrentUser for other type you need Admin Access]
```
RegistryHelper.AddOrUpdateKey("myKey", "myFolder", value);
//OR
RegistryHelper.AddOrUpdateRegistryKey("myKey4", "myFolder", "test", HKEYType.LocalMachine);
```

Get Key [you can cast value to any type you want]
```
RegistryHelper.GetKey<bool>("myKey", "myFolder");
RegistryHelper.GetKey<string>("myKey", "myFolder");
```

Delete Key [default value for IsDeleteSubFolder is False]
```
RegistryHelper.DeleteKey("myKey", "myFolder");
// OR
RegistryHelper.DeleteKey("myKey", "myFolder", True);
```

***
### Added Main Content Background and LiveStyle Background
``` 
<hc:MainContentBackground hc:BorderElement.CornerRadius="5">
    <Button Content="Click" Width="200"/>
</hc:MainContentBackground>

// OR
<hc:MainContentBackground Background="White" Style="{StaticResource LiveStyle}">
    <Button Content="Click" Width="200"/>
</hc:MainContentBackground>
```