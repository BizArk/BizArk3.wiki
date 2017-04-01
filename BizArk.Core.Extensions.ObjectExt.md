[Back to BizArk.Core API Reference](BizArk.Core-API-Reference)

Extends the Object class.

## Static Methods
* `public static T To<T>(this object obj)` - Converts the value to the specified type.
* `public static object GetValue(this object obj, string propertyName)` - Gets the value for the given property name. Uses [ObjectUtil.GetValue](BizArk.Core.Util.ObjectUtil.GetValue) so you can use any propertyName that supports.
* `public static T GetValue<T>(this object obj, string propertyName)` - Gets the value for the given property name. Uses [ObjectUtil.GetValue](BizArk.Core.Util.ObjectUtil.GetValue) so you can use any propertyName that supports.
* `public static int GetInt(this object obj, string propertyName)` - Gets the value for the given property name. Uses [ObjectUtil.GetValue](BizArk.Core.Util.ObjectUtil.GetValue) so you can use any propertyName that supports.
* `public static string GetString(this object obj, string propertyName)` - Gets the value for the given property name. Uses [ObjectUtil.GetValue](BizArk.Core.Util.ObjectUtil.GetValue) so you can use any propertyName that supports.
* `public static bool GetBoolean(this object obj, string propertyName)` - Gets the value for the given property name. Uses [ObjectUtil.GetValue](BizArk.Core.Util.ObjectUtil.GetValue) so you can use any propertyName that supports.
* `public static decimal GetDecimal(this object obj, string propertyName)` - Gets the value for the given property name. Uses [ObjectUtil.GetValue](BizArk.Core.Util.ObjectUtil.GetValue) so you can use any propertyName that supports.
* `public static ValidationResult[] Validate(this object obj)` - Uses DataAnnotations to validate the properties of the object.
* `public static NameValue[] GetNameValues(this object obj)` - Gets a collection of name/value pairs based on the public properties of an object.
* `public static IDictionary<string, object> ToPropertyBag(this object obj)` - Normalizes a number of different types into a dictionary. Works with DataRow, DataTable, IDataReader, IDictionary, or POCO.
