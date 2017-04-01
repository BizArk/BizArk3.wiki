[Back to BizArk.Core API Reference](BizArk.Core-API-Reference)

Provides extension methods to make it easier to work with dictionaries.

## Static Methods
* `public static dynamic ToDynamic<TVal>(this IDictionary<string, TVal> dict)` - Converts the dictionary into a dynamic object (ExpandoObject).
* `public static TRet TryGetValue<TKey, TVal, TRet>(this IDictionary<TKey, TVal> dict, TKey key, TRet dflt = default(TRet))` - Gets the specified value from the dictionary. Converts to the given type.
