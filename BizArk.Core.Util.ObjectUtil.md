[Back to BizArk.Core API Reference](BizArk.Core-API-Reference)

Provides utility methods for working with objects.

## Static Methods
* `public static IDictionary<string, object> ToPropertyBag(object obj)` - Converts the object to a dictionary with name/value pairs.
* `public static T GetValue<T>(object obj, string key, T dflt = default(T))` - Gets the value from the object with the given name. Uses . notation to find values in object graphs. Supports array syntax as well, but does not support method calls. If any of the properties in the chain are null, dflt is returned. Uses ConvertEx to return the value.
* `public static object GetValue(object obj, string key)` - Gets the value from the object with the given name. Uses . notation to find values in object graphs. Supports array syntax as well, but does not support method calls. If any of the properties in the chain are null, null is returned.
* `public static bool TryGetValue<T>(object obj, string key, out T value, T dflt = default(T))` - Tries to get the value. Returns false if the key is not valid. If we simply can't reach the object in question, returns true, but value will be null.
* `public static bool TryGetValue(object obj, string key, out object value)` - Tries to get the value. Returns false if the key is not valid. If we simply can't reach the object in question, returns true, but value will be null.
* `public static IEnumerable<string> GetPropertyNames(string key)` - Gets the property names from the key. Indexed properties are returned with square brackets.
