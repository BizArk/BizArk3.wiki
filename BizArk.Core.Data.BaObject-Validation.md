[Back to BizArk.Core.Data.BaObject](BizArk.Core.Data.BaObject)

The BaObject provides data validation. Validation rules are derived, where possible, from the schema object used to initialize the BaObject.

## Supported Validation by Schema Data Type
* `BaObject` - Copies the validation rules from the fields in the BaObject schema object.
* `DataRow` And `DataTable` - Uses rules from the DataColumns to set validation rules.
	* Required = !DataColumn.AllowDBNull
	* MaxLength = DataColumn.MaxLength	
* `IDataReader` - Does not support validation rules.
* `object` - Gets the validation attributes from the properties of the object.

## Examples
This example demonstrates adding a validation rule to the Nbr field.  

	var baObj = new Core.Data.BaObject(true, new { Nbr = 123, Str = (string)null });
	baObj.Fields["Nbr"].Validators.Range(0, 1000);

	baObj["Nbr"] = 1234;

	// Prints "The field Nbr must be between 0 and 1000."
	var errs = baObj.Validate();
	foreach (var err in errs)
		Console.WriteLine(err.ErrorMessage);

This example demonstrates using a custom validation rule.  

	var baObj = new Core.Data.BaObject(true, new { Nbr = 123, Str = (string)null });
	baObj.Fields["Nbr"].Validators.Custom((val) =>
	{
		// Only check integers. Leave other rules to deal with empty or invalid values.
		if (!(val is int)) return true;
		return ((int)val) != 1234;
	}, "Nbr cannot be 1234.");

	baObj["Nbr"] = 1234;

	// Prints "Nbr cannot be 1234."
	var errs = baObj.Validate();
	foreach (var err in errs)
		Console.WriteLine(err.ErrorMessage);
