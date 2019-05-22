Grid control with easy to use in rows or columns

# Usage
First add HandyControl refrence
```
xmlns:controls="https://handyorg.github.io/handycontrol"
```
then in your xaml
```
<StackPanel Margin="32">
            <controls:Row>
                <controls:Col>
                    <Border Background="{DynamicResource BorderBrush}"/>
                </controls:Col>
                <controls:Col>
                    <Border Background="{DynamicResource SecondaryBorderBrush}"/>
                </controls:Col>
            </controls:Row>
        </StackPanel>
```
You must use **controls:Row** to use the row and **controls:Col** for column