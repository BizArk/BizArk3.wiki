[Back to BizArk.Core.ConvertEx](BizArk.Core.ConvertEx)

Converts the value to the specified type. 

## Overrides
* `public static T To<T>(object value)`
	* `<T>` - The type to convert to.
	* `object value` - The value to convert from.
* `public static object To(object value, Type to, IFormatProvider provider = null)`
	* `object value` - The value to convert from.
	* `Type to` - The type to convert to.
	* `IFormatProvider provider` - The IFormatProvider to use for the conversion.

## Examples
* `ConvertEx.To<int>("1")` - 1
* `ConvertEx.To<bool>("yes")` - true
* `ConvertEx.To<int>(null)` - 0
* `ConvertEx.To<MyBaseType>(myDerivedType)` - myDerivedType (just returns the reference, cast to MyBaseType)

## Conversion Order
It can use a number of different conversion techniques depending on what is most appropriate based on the type of the value and the type it is converting to. The following lists explains the order that the checks are made in.
1. Null to empty - Returns the default empty value if null is passed in as the value to convert from.
2. Cast - No conversion necessary if the value can be cast to the appropriate type.
3. Enum - Conversion from/to an enumeration.
4. String to Boolean - Used when we are converting from a string to a boolean. Valid values for true are "true", "t", "yes", "ok", "aye", "yep", "yea", everything else is false.
5. IConvertible - Used when the type we are converting from/to implements the IConvertible interface.
6. TypeConverter - Used when a TypeConverter exists for either the type we are converting to or from that can convert to the other type.
7. Static Methods - Finds a static method that takes one type and returns the other. 
8. Constructor - Checks to see if there is a constructor for the To type that takes a parameter that supports the From type.
9. Convert method - Used when the type we are converting from defines an instance method called ToXXX where XXX is the name of the type we are converting to with some common aliases allowed (example ToBool or ToInt instead of ToBoolean and ToInt32). The method must return the type we are converting to.
