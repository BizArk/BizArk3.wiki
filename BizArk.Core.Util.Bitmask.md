[Back to BizArk.Core API Reference](BizArk.Core-API-Reference)

Provides a simple way to work with a bitmask.

NOTE: This is an abstract class. It is expected that you create a strongly typed class that derives from Bitmask and exposes public properties with descriptive names for getting/setting the values in the bitmask.

## Constructors
* `protected Bitmask(int value)`

## Properties
* `public int Value { get; }` - Gets the bitmask value.

## Methods
* `protected bool GetBit(int bitNum)` - Returns the value of the specified bit in the bitmask.
* `protected void SetBit(int bitNum, bool val)` - Sets the specified bit in the bitmask.
* `public override string ToString()` - Gets a string that represents the bitmask. Intended for debugging purposes.

## Examples
```c#
public class MyOptions : Bitmask
{
	public MyOptions(int value)
		: base(value)
	{
	}

	public bool Option1
	{
		get { return GetBit(1); }
		set { SetBit(1, value); }
	}

	public bool Option2
	{
		get { return GetBit(2); }
		set { SetBit(2, value); }
	}

}

static void Main(string[] args)
{
	var options = new MyOptions(0);
	options.Option1 = false;
	options.Option2 = true;

	// Prints "[0000][0000][0000][0000][0000][0000][0000][0010]"
	Console.WriteLine(options);
}
```
