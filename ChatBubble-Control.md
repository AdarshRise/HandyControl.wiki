The NumericUpDown control is used to increase or decrease a numeric value.

# Usage
First add HandyControl refrence
```
 xmlns:controls="https://handyorg.github.io/handycontrol"
```
then in your xaml
```
<userControl:ChatBox>
   <userControl:ChatBox.Background>
                    <ImageBrush ImageSource="/HandyControlDemo;component/Resources/Img/Chat/chat_back2.jpg" Stretch="Uniform"/>
                </userControl:ChatBox.Background>
</userControl:ChatBox>
```

```
 <UserControl x:Class="HandyControlDemo.UserControl.ChatBox"
             xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
             xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
             xmlns:mc="http://schemas.openxmlformats.org/markup-compatibility/2006" 
             xmlns:d="http://schemas.microsoft.com/expression/blend/2008"
              xmlns:controls="https://handyorg.github.io/handycontrol"
             mc:Ignorable="d" 
             Height="486"
             Effect="{StaticResource EffectShadow5}"
             Background="{DynamicResource RegionBrush}"
             DataContext="{Binding ChatBox,Source={StaticResource Locator}}"
             Width="300">
    <Grid>
        <Grid.RowDefinitions>
            <RowDefinition/>
            <RowDefinition Height="Auto"/>
        </Grid.RowDefinitions>
        <ListBox ScrollViewer.HorizontalScrollBarVisibility="Disabled" ScrollViewer.CanContentScroll="False"  Background="Transparent" controls:ChatBubble.MaxWidth="300" BorderThickness="0" Style="{StaticResource StackPanelVerticalListBox}" ItemsSource="{Binding ChatInfos}">
            <controls:Interaction.Triggers>
                <controls:RoutedEventTrigger RoutedEvent="controls:ChatBubble.Selected">
                    <controls:EventToCommand Command="{Binding ReadMessageCmd}" PassEventArgsToCommand="True" />
                </controls:RoutedEventTrigger>
            </controls:Interaction.Triggers>
            <ListBox.ItemTemplate>
                <DataTemplate>
                    <controls:ChatBubble Role="{Binding Role}" Type="{Binding Type}" Content="{Binding Message}" Tag="{Binding}"/>
                </DataTemplate>
            </ListBox.ItemTemplate>
        </ListBox>
        <Border Background="{DynamicResource DarkDefaultBrush}" Grid.Row="1">
            <Grid>
                <Grid.ColumnDefinitions>
                    <ColumnDefinition Width="Auto"/>
                    <ColumnDefinition/>
                    <ColumnDefinition Width="Auto"/>
                </Grid.ColumnDefinitions>
                <ToggleButton Name="ToggleButtonAudio" controls:BorderElement.CornerRadius="15" Width="30" Height="30" Padding="7" Margin="6" controls:IconSwitchElement.Geometry="{StaticResource AudioGeometry}" controls:IconSwitchElement.GeometrySelected="{StaticResource KeyboardGeometry}" Style="{StaticResource ToggleButtonIcon}"/>
                <Button Command="{Binding OpenImageCmd}" Grid.Column="2" Margin="6,0,6,0" controls:BorderElement.CornerRadius="15" Width="30" Height="30" Padding="7" controls:IconElement.Geometry="{StaticResource ImageGeometry}"/>
                <TextBox Grid.Column="1" Text="{Binding ChatString,UpdateSourceTrigger=PropertyChanged}" Visibility="{Binding IsChecked,ElementName=ToggleButtonAudio,Converter={StaticResource Boolean2VisibilityReConverter}}">
                    <controls:Interaction.Triggers>
                        <controls:EventTrigger EventName="KeyDown">
                            <controls:EventToCommand Command="{Binding SendStringCmd}" PassEventArgsToCommand="True" />
                        </controls:EventTrigger>
                    </controls:Interaction.Triggers>
                </TextBox>
                <Button Grid.Column="1" Visibility="{Binding IsChecked,ElementName=ToggleButtonAudio,Converter={StaticResource Boolean2VisibilityConverter}}" Content="{x:Static controls:Lang.PushToTalk}" HorizontalAlignment="Stretch">
                    <controls:Interaction.Triggers>
                        <controls:EventTrigger EventName="PreviewMouseLeftButtonDown">
                            <controls:EventToCommand Command="{Binding StartRecordCmd}"/>
                        </controls:EventTrigger>
                        <controls:EventTrigger EventName="PreviewMouseLeftButtonUp">
                            <controls:EventToCommand Command="{Binding StopRecordCmd}"/>
                        </controls:EventTrigger>
                    </controls:Interaction.Triggers>
                </Button>
            </Grid>
        </Border>
    </Grid>
</UserControl>

```

![](https://github.com/HandyOrg/HandyControl/blob/master/Resources/ChatBubble.png)