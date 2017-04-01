[Back to BizArk.Core API Reference](BizArk.Core-API-Reference)

Ensures the value is contained within the set of values.

## Constructors
* `public SetAttribute(object[] values, IEqualityComparer comparer = null)`  
* `public SetAttribute(string[] values, bool ignoreCase)`  

## Properties
* `public IEqualityComparer Comparer { get; }` - Gets the comparer to use to compare the values. If not set, uses Values[x].Equals(value).
* `public object[] Values { get; }` - Gets the set of valid values.

## Methods
* `public override bool IsValid(object value)` - Checks that the value of the data field is valid.

## Examples
```c#
var validator = new SetAttribute(new string[] { "one", "two", "three" }, true);

// Prints "Is Valid: False"
Console.WriteLine($"Is Valid: {validator.IsValid("four")}");
```
