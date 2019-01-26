Imagine that you want to create a tutorial in your app or just want to make the filling of a simple and boring form a much more entertaining experience. Using a “step by step” is the ideal way of keeping the user engaged but also making them follow a very streamlined process while at the same time achieving a sense of completion when the steps are over.

# Usage
First add HandyControl refrence
```
xmlns:controls="clr-namespace:HandyControl.Controls;assembly=HandyControl"
```
then in your xaml
```
 <Grid Name="PanelMain">
<controls:StepBar>
                <controls:StepBarItem Content="Register"/>
                <controls:StepBarItem Content="BasicInfo"/>
                <controls:StepBarItem Content="UploadFile"/>
                <controls:StepBarItem Content="Complete"/>
</controls:StepBar>
</Grid>
```
Now we need 2 buttons to go back and next, We will connect a specific command to buttons And all the tasks are done automatically.
```
<StackPanel>
 <Button Command="{Binding PrevCmd}" CommandParameter="{Binding ElementName=PanelMain}" Content="Prev"/>
 <Button Command="{Binding NextCmd}" CommandParameter="{Binding ElementName=PanelMain}" Content="Next"/>
</StackPanel>
```
# Properties
### Dock
You can use StepBar in horizontal and vertical modes
```
<controls:StepBar Dock="Bottom">
                <controls:StepBarItem Content="Register"/>
                <controls:StepBarItem Content="BasicInfo"/>
                <controls:StepBarItem Content="UploadFile"/>
                <controls:StepBarItem Content="Complete"/>
</controls:StepBar>
```
Note: if you want to use **Dock="Left"** or **Dock="Right"** you should set **ItemsSource** and **ItemTemplate** for your steps.
```
<controls:StepBar ItemsSource="{Binding DataList}" Dock="Left">
                <controls:StepBar.ItemTemplate>
                    <DataTemplate>
                        <StackPanel>
                            <TextBlock Text="{Binding Header}" FontSize="16" FontWeight="Bold" HorizontalAlignment="Left"/>
                            <TextBlock Margin="0,4,0,0" Text="{Binding Content}"/>
                        </StackPanel>
                    </DataTemplate>
                </controls:StepBar.ItemTemplate>
</controls:StepBar>
```
and final step
```
internal List<StepBarDemoModel> GetStepBarDemoDataList()
        {
            return new List<StepBarDemoModel>
            {
                new StepBarDemoModel
                {
                    Header = "Step 1",
                    Content = Register
                },
                new StepBarDemoModel
                {
                    Header = "Step 2",
                    Content = BasicInfo
                },
                new StepBarDemoModel
                {
                    Header = "Step 3",
                    Content = UploadFile
                },
                new StepBarDemoModel
                {
                    Header = "Step 4",
                    Content = Complete
                }
            };
        }
```

```
public class StepBarDemoViewModel : ViewModelBase
    {
        /// <summary>
        ///     数据列表
        /// </summary>
        private List<StepBarDemoModel> _dataList;

        /// <summary>
        ///     数据列表
        /// </summary>
        public List<StepBarDemoModel> DataList
        {
            get => _dataList;
            set => Set(ref _dataList, value);
        }

        public StepBarDemoViewModel(DataService dataService)
        {
            DataList = dataService.GetStepBarDemoDataList();
        }

        /// <summary>
        ///     下一步
        /// </summary>
        public RelayCommand<Panel> NextCmd => new Lazy<RelayCommand<Panel>>(() => new RelayCommand<Panel>(Next)).Value;

        /// <summary>
        ///     上一步
        /// </summary>
        public RelayCommand<Panel> PrevCmd => new Lazy<RelayCommand<Panel>>(() => new RelayCommand<Panel>(Prev)).Value;

        private void Next(Panel panel)
        {
            foreach (var stepBar in panel.Children.OfType<StepBar>())
            {
                stepBar.Next();
            }
        }

        private void Prev(Panel panel)
        {
            foreach (var stepBar in panel.Children.OfType<StepBar>())
            {
                stepBar.Prev();
            }
        }
    }
```
***

![](https://github.com/ghost1372/HandyControl/blob/master/Resources/StepBar.png)