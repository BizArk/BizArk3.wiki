[Back to BizArk.Core.ConvertEx](BizArk.Core.ConvertEx)

Attempts to convert the value to the specified type. 

## Overrides
* `public static bool Try<T>(object value, out T convertedValue)`
	* `<T>` - The type to convert the value to.
	* `object value` - The value to convert from.
	* `T convertedValue` - The converted value.
* `public static bool Try(object value, Type to, out object convertedValue)`
	* `object value` - The value to convert from.
	* `Type to` - The type to convert to.
	* `object convertedValue` - The converted value.

## Examples
```c#
int val;
if(ConvertEx.Try("123", out val))
{
	// Do something amazing!
}
```