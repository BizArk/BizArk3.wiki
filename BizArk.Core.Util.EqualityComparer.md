[Back to BizArk.Core API Reference](BizArk.Core-API-Reference)

Provides a way to compare two values using a lambda expression.

## Constructors
* `public EqualityComparer(Func<T, T, bool> comparer, Func<T, int> hashCode = null)`

## Properties
* `public Func<T, T, bool> Comparer { get; }` - Gets the function that compares two values and returns true if they are equal.
* `public Func<T, int> HashCode { get; }` - Gets the the function that gets the hash code for the object. Must be set to work properly with LINQ. The hash code should be based on the same criteria as the Comparer.

## Methods
* `public bool Equals(T x, T y)` - Determines whether the specified objects are equal.
* `public int GetHashCode(T obj)` - Returns a hash code for the specified object.

## Examples
```c#
var comp = new EqualityComparer<int>((val1, val2) =>
{
	return val1.Equals(val2);
});
			
// Prints "Is Equal: True"
Console.WriteLine($"Is Equal: {comp.Equals(1, 1)}");

// Prints "Is Equal: False"
Console.WriteLine($"Is Equal: {comp.Equals(1, 2)}");
```
