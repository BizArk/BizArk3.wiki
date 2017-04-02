[Back to BizArk.Core API Reference](BizArk.Core-API-Reference)

Wraps an object so it can be accessed via a dictionary interface using dot syntax like -> `myobject.contacts[john].Email`. 

This class is used as the Property Bag container for POCOs. It can be used anywhere you want to have dictionary access to the properties in an object graph. This is especially useful when paired with [StringTemplate](BizArk.Core.Util.StringTemplate).

NOTE: When getting data from a dictionary, don't include quotes around the key (eg, Contacts[John], not ~~Contacts["John"]~~).

## Constructors
public ObjectDictionary(object obj)

## Properties
* `public object Object { get; }` - Gets the object that this dictionary wraps.
* `public object this[string key] { get; }` - Gets the value.

## Methods
* `public bool TryGetValue(string key, out object value)` - Gets the value associated with the specified key.

## Examples
This example is derived from the unit test. It shows how you can use complex keys to fetch values from properties, arrays, and dictionaries.
```c#
static void Main(string[] args)
{
	var test = CreateTestStructure();
	var dict = new ObjectDictionary(test);

	var value = dict["Test2.Numbers[1]"];
	
	// Prints "The value is 2"
	Console.WriteLine($"The value is {value}");

	value = dict["Test2.Greeters[Maria].Greeting"];
	
	// Prints "The value is Hola Mundo"
	Console.WriteLine($"The value is {value}");
}

private Test1 CreateTestStructure()
{
	var test1 = new Test1();
	test1.Name = "Gunther";
	var test2 = test1.Test2 = new Test2(1, 2, 3, 5, 7, 11, 13, 17, 19);
	var greeters = test2.Greeters = new Dictionary<string, Test3>();
	greeters.Add("Maria", new Test3("Hola Mundo"));
	greeters.Add("Gunther", new Test3("Hallo Welt"));
	greeters.Add("Rachel", new Test3("שלום עולם"));
	var test3 = test2.Test3 = new Test3("Hello World");
	return test1;
}

private class Test1
{
	public string Name { get; set; }
	public Test2 Test2 { get; set; }
}

private class Test2
{
	public Test2(params int[] numbers)
	{
		Numbers = numbers;
	}
	public int[] Numbers { get; set; }
	public Dictionary<string, Test3> Greeters { get; set; }
	public Test3 Test3 { get; set; }
}

private class Test3
{
	public Test3(string greeting)
	{
		Greeting = greeting;
	}
	public string Greeting { get; set; }
}
```
