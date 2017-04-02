[Back to BizArk.Core API Reference](BizArk.Core-API-Reference)

Represents a mathmatical range of values.

## Constructors
* `public Range(T start, T end)` - Creates an instance of Range.

## Properties
* `public T Start { get; private set; }` - Gets the start of the range.
* `public T End { get; }` - Gets the end of the range.

## Methods
* `public bool Includes(T value)` - Determines if the given value is within the range of acceptable values.

## Examples
```c#
var myRange = new Range<long>(0, 5);

// Prints "Included in range? True"
Console.WriteLine($"Included in range? {myRange.Includes(3)}");
```