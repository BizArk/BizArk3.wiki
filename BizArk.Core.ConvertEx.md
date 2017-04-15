[Back to BizArk.Core API Reference](BizArk.Core-API-Reference)

This class provides the ability to convert types beyond what is provided by the System.Convert class. By default, the following strategies for converting values are tried in this order...

1. **Null Value:** If the value is null, returns the default value for the requested type. Ex, `ConvertEx.To<int>(null)` return 0.
2. **Assignable From:** If the value that was passed in can be assigned to the requested type, just returns the value with no conversion.
3. **Enum:** Attempts to convert string or numbers to/from the enumeration type. `ConvertEx.To<MyEnum>("1")` returns the second enum value (if you didn't set values). `ConvertEx.To<MyEnum>("MyValue")` return MyEnum.MyValue if it exists in the enum.
4. **String-to-Bool:** Converts strings to booleans using StringToBoolConversionStrategy.TrueValues array to determine true. Defaults to `["true", "t", "yes", "ok", "aye", "yep", "yea"]`. Everything else evaluates to false.
5. **Convertible:** If the type of the value implements `IConvertible`, attempts to use that to convert the value to any of the types that `IConvertible` supports. (NOTE: This is the only type of conversion that Convert supports).
6. **Type Converter:** Attempts to use `TypeConverters` to convert the value to/from the requested type.
7. **Static Method:** Looks for a static method on the requested type that takes the value and returns an instance of the requested type. Will also look for a static method on the data type of the value for a static method that takes the value and returns the requested type. Ex, `public static MyToType FromMyValueType(value)`. 
8. **Ctor:** Looks for a constructor on the requested type that takes the the value.
9. **Convert Method:** Looks for an instance method on the value that starts with the word "To" and ends with the name of the requested data type and returns that type as well. Ex, `public MyToType ToMyToType()`.


## Static Methods
* [`public static T GetDefaultEmptyValue<T>()`](BizArk.Core.ConvertEx.GetDefaultEmptyValue) - Gets the default value that represents empty for the given type.
* [`public static object GetDefaultEmptyValue(Type type)`](BizArk.Core.ConvertEx.GetDefaultEmptyValue) - Gets the default value that represents empty for the given type.
* [`public static bool IsEmpty(object value)`](BizArk.Core.ConvertEx.IsEmpty) - Checks to see if the value is considered to have no value.
* [`public static T To<T>(object value)`](BizArk.Core.ConvertEx.To) - Converts the value to the specified type. 
* [`public static object To(object value, Type to, IFormatProvider provider = null)`](BizArk.Core.ConvertEx.To) - Converts the value to the specified type. 
* `public static bool ToBool(object value)` - Converts the value to a Boolean.
* `public static byte ToByte(object value)` - Converts the value to a Byte.
* `public static char ToChar(object value)` - Converts the value to a Char.
* `public static DateTime ToDateTime(object value)` - Converts the value to a DateTime.
* `public static decimal ToDecimal(object value)` - Converts the value to a Decimal.
* `public static double ToDouble(object value)` - Converts the value to a Double.
* `public static float ToFloat(object value)` - Converts the value to a Single.
* `public static int ToInt(object value)` - Converts the value to a Int32.
* `public static long ToLong(object value)` - Converts the value to a Int64.
* `public static sbyte ToSByte(object value)` - Converts the value to a SByte.
* `public static short ToShort(object value)` - Converts the value to a Int16.
* `public static float ToSingle(object value)` - Converts the value to a Single.
* `public static string ToString(object value)` - Converts the value to a String. 
* `public static uint ToUInt(object value)` - Converts the value to a UInt32.
* `public static ulong ToULong(object value)` - Converts the value to a UInt64.
* `public static ushort ToUShort(object value)` - Converts the value to a UInt16.
* [`public static bool Try<T>(object value, out T convertedValue)`](BizArk.Core.ConvertEx.Try) - Attempts to convert the value to the specified type. 
* [`public static bool Try(object value, Type to, out object convertedValue)`](BizArk.Core.ConvertEx.Try) - Attempts to convert the value to the specified type. 
