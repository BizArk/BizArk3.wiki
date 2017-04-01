[Back to BizArk.Core.ConvertEx](BizArk.Core.ConvertEx)

Checks to see if the value is empty. The value is empty if it is null, DBNull, or matches the MinValue, MaxValue, or Empty fields of the values type.

`public bool IsEmpty(object value)`  
* `object value` - The value to check if it is empty or not.


## Examples
* `ConvertEx.IsEmpty(0)` - True (0 is considered empty for numeric values)
* `ConvertEx.IsEmpty(int.MinValue)` - True
* `ConvertEx.IsEmpty(int.MaxValue)` - True
* `ConvertEx.IsEmpty(123)` - False
* `ConvertEx.IsEmpty(null)` - True
* `ConvertEx.IsEmpty(DBNull.Value)` - True
* `ConvertEx.IsEmpty("")` - True
* `ConvertEx.IsEmpty("Hello World!")` - False
* `ConvertEx.IsEmpty(new MyClass())` - False
