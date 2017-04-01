[Back to BizArk.Core.Data.BaObject](BizArk.Core.Data.BaObject)

Returns a dictionary of changed values.

`public virtual IDictionary<string, object> GetChanges(params string[] ignore)`  
* `string[] ignore` - Excludes these fields from the results. Useful for readonly or restricted fields.

## Examples
	var obj = new BaObject(true, new { Nbr = 0, Str = (string)null });

	var changes = obj.GetChanges();

	// Prints "Changes: 0"
	Console.WriteLine($"Changes: {changes.Count}");

	obj["Nbr"] = 123;
	changes = obj.GetChanges();

	// Prints "Nbr = 123"
	foreach (var change in changes)
		Console.WriteLine($"{change.Key} = {change.Value}");

	obj["Str"] = "Hello World!";
	changes = obj.GetChanges("Nbr");

	// Prints "Str = Hello World"
	foreach (var change in changes)
		Console.WriteLine($"{change.Key} = {change.Value}");
