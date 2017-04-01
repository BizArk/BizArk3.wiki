[Back to BizArk.Core API Reference](BizArk.Core-API-Reference)

Provides extension methods for string arrays.

## Static Methods
* [`public static T[] Convert<T>(this Array arr)`](BizArk.Core.Extensions.ArrayExt.Convert) - Converts the array to a different type.
* [`public static Array Convert(this Array arr, Type elementType)`](BizArk.Core.Extensions.ArrayExt.Convert.) - Converts the array to a different type.
* [`public static string[] RemoveEmpties(this string[] arr)`](BizArk.Core.Extensions.ArrayExt.RemoveEmpties) - Creates a new array that contains the non-empty elements of the given array.
* [`public static Array RemoveEmpties(this Array arr)`](BizArk.Core.Extensions.ArrayExt.RemoveEmpties) - Creates a new array that contains the non-empty elements of the given array.
* [`public static string Join(this Array arr, string separator)`](BizArk.Core.Extensions.ArrayExt.Join) - Joins the elements of an array together as a string using the given separator.
* [`public static int IndexOf(this Array arr, object val)`](BizArk.Core.Extensions.ArrayExt.IndexOf) - Searches for the specified object and returns the index of the first occurrence within the entire one-dimensional System.Array.
* [`public static bool Contains(this Array arr, object val)`](BizArk.Core.Extensions.ArrayExt.Contains) - Determines if the array contains the given value.
* [`public static Array Copy(this Array arr)`](BizArk.Core.Extensions.ArrayExt.Copy) - Copies the array to a new array of the same type.
* [`public static string ToHex(this IEnumerable<byte> bytes)`](BizArk.Core.Extensions.ArrayExt.ToHex) - Converts the collection of bytes into a hex strings (no prefix).
