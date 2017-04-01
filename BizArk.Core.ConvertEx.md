[Back to BizArk.Core API Reference](BizArk.Core-API-Reference)

This class provides the ability to convert types beyond what is provided by the System.Convert class.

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
