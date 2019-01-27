Pagination control Helps you Display information on multiple pages.

# Usage
First add HandyControl refrence
```
xmlns:controls="clr-namespace:HandyControl.Controls;assembly=HandyControl"
```
then in your xaml
```
<controls:Pagination>
                
</controls:Pagination>
```
after that You can use pagination with the help of **MaxPageCount** and **PageIndex** properties

This is an example of how this control works with data grid
```
<controls:Pagination MaxPageCount="10" PageIndex="{Binding PageIndex}">
                <i:Interaction.Triggers>
                    <i:EventTrigger EventName="PageUpdated">
                        <i:EventToCommand Command="{Binding PageUpdatedCmd}" PassEventArgsToCommand="True" />
                    </i:EventTrigger>
                </i:Interaction.Triggers>
            </controls:Pagination>
```

```
  <DataGrid ItemsSource="{Binding DataList}">
                <DataGrid.Columns>
                    <DataGridTextColumn Binding="{Binding Index}" Header="Index"/>
                    <DataGridTextColumn Binding="{Binding Name}" Header="Name"/>
                    <DataGridTextColumn Binding="{Binding Remark}" Header="Remark"/>
                </DataGrid.Columns>
  </DataGrid>
```

```
public class PaginationDemoViewModel : ViewModelBase
    {
        /// <summary>
        ///     所有数据
        /// </summary>
        private readonly List<DemoDataModel> _totalDataList;

        /// <summary>
        ///     显示的数据
        /// </summary>
        private List<DemoDataModel> _dataList;

        /// <summary>
        ///     显示的数据
        /// </summary>
        public List<DemoDataModel> DataList
        {
            get => _dataList;
            set => Set(ref _dataList, value);
        }

        /// <summary>
        ///     页码
        /// </summary>
        private int _pageIndex = 1;

        /// <summary>
        ///     页码
        /// </summary>
        public int PageIndex
        {
            get => _pageIndex;
            set => Set(ref _pageIndex, value);
        }

        public PaginationDemoViewModel(DataService dataService)
        {
            _totalDataList = dataService.GetDemoDataList(100);
            DataList = _totalDataList.Take(10).ToList();
        }

        /// <summary>
        ///     页码改变命令
        /// </summary>
        public RelayCommand<FunctionEventArgs<int>> PageUpdatedCmd =>
            new Lazy<RelayCommand<FunctionEventArgs<int>>>(() =>
                new RelayCommand<FunctionEventArgs<int>>(PageUpdated)).Value;

        /// <summary>
        ///     页码改变
        /// </summary>
        private void PageUpdated(FunctionEventArgs<int> info)
        {
            DataList = _totalDataList.Skip((info.Info - 1) * 10).Take(10).ToList();
        }
    }
```
***

![](https://github.com/ghost1372/HandyControl/blob/master/Resources/Pagination.gif)