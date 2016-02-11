Data validation should work the same way WPF's `TextBox` works:

```xaml
<currency:CurrencyTextBox Number="{Binding Number, ValidatesOnDataErrors=True}">
  <currency:CurrencyTextBox.Style>
    <Style TargetType="{x:Type currency:CurrencyTextBox}">
      <Style.Triggers>
        <Trigger Property="Validation.HasError" Value="true">
          <Setter Property="FrameworkElement.ToolTip"
                  Value="{Binding RelativeSource={RelativeSource self}, Path=(Validation.Errors).CurrentItem.ErrorContent}" />
        </Trigger>
      </Style.Triggers>
    </Style>
  </currency:CurrencyTextBox.Style>
</currency:CurrencyTextBox>
```

Then make sure the class containing the Number property implements `IDataErrorInfo`

```c#
public string Error
{
  get { throw new System.NotImplementedException(); }
}

public string this[string columnName]
{
  get
  {
    if (columnName == "Number" && (_number < 0 || _number > 10))
    {
      "Number must be between zero and ten.";
    }
    else
    {
      return null;
    }
  }
}
```

For more details, view the example project included with the source.