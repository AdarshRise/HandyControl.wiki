This just replaces the standard TabControl when you drop in the library, nothing fancy to activate it. 

## Usage
```
 <TabControl>
                    <TabItem Header="Title">
                        
                    </TabItem>
                    <TabItem Header="Title">
                        
                    </TabItem>
</TabControl>
```

# Properties
### TabStripPlacement
you can set tab placement in
* **Right**
* **Left**
* **Bottom**
* **Top**
```
<TabControl TabStripPlacement="Right">
```
There is 3 style for TabControl just follow this:
```
 <TabControl Style="{StaticResource TabControlInLine}">
                    <TabItem Header="Title">
                        
                    </TabItem>
                    <TabItem Header="Title">
                        
                    </TabItem>
</TabControl>
```
### TabControl includes the following styles
* * **TabControlInLine**
* * **TabControlCapsule**
* * **TabControlCapsuleSolid**
***

![](https://github.com/HandyOrg/HandyControl/blob/master/Resources/TabControl.png)