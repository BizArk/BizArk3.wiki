[Back to BizArk.Core API Reference](BizArk.Core-API-Reference)

List of validation rules for [BaField](BizArk.Core.Data.BaField) objects.

This is a list of System.ComponentModel.DataAnnotations.ValidationAttribute objects. For simplicity, a number of helper methods are provided to automatically add validation rules to the list. To make using this simpler, these helper methods return the BaValidatorList instance so that they can be chained.

## Methods
* `public BaValidatorList CreditCard(string errMsg = null)` - Adds a CreditCardAttribute.
* `public BaValidatorList Custom(Func<object, bool> validate, string errMsg = null)` - Adds a [CustomAttribute](BizArk.Core.DataAnnotations.CustomAttribute).
* `public BaValidatorList EmailAddress(string errMsg = null)` - Adds an EmailAddressAttribute.
* `public BaValidatorList MaxLength(int length, string errMsg = null)` - Adds a MaxLengthAttribute.
* `public BaValidatorList MinLength(int length, string errMsg = null)` - Adds a MinLengthAttribute.
* `public BaValidatorList Phone(string errMsg = null)` - Adds a PhoneAttribute.
* `public BaValidatorList Range(double min, double max, string errMsg = null)` - Adds a RangeAttribute.
* `public BaValidatorList Range(int min, int max, string errMsg = null)` - Adds a RangeAttribute.
* `public BaValidatorList RegularExpression(string pattern, string errMsg = null)` - Adds a RegularExpressionAttribute.
* `public BaValidatorList Required(string errMsg = null)` - Adds a RequiredAttribute.
* `public BaValidatorList Set(object[] values, string errMsg = null)` - Adds a [SetAttribute](BizArk.Core.DataAnnotations.SetAttribute).
* `public BaValidatorList Set(object[] values, IEqualityComparer comparer, string errMsg = null)` - Adds a [SetAttribute](BizArk.Core.DataAnnotations.SetAttribute).
* `public BaValidatorList Set(string[] values, bool ignoreCase, string errMsg = null)` - Adds a [SetAttribute](BizArk.Core.DataAnnotations.SetAttribute).
* `public BaValidatorList StringLength(int max, string errMsg = null)` - Adds a StringLengthAttribute.
* `public BaValidatorList StringLength(int min, int max, string errMsg = null)` - Adds a StringLengthAttribute.
* `public BaValidatorList Url(string errMsg = null)` - Adds a UrlAttribute.

## Examples
```c#
var baObj = new BaObject(true, new { Email = (string)null, Password = (string)null });

baObj.Fields["Email"].Validators
	.EmailAddress()
	.Required();

baObj.Fields["Password"].Validators
	.StringLength(8, 250)
	.Custom((val) =>
	{
		var pwd = val as string;
		// Let other validation rules handle null or invalid type.
		if (pwd == null) return true; 
		// Super amazing password security logic here.
		if (pwd.Equals("password", StringComparison.CurrentCultureIgnoreCase)) return false;
		return true;
	})
	.Required();

baObj["Email"] = "notanemail";
baObj["Password"] = "password";

var errs = baObj.Validate();

// Prints...
// The Email field is not a valid e-mail address.
// The field Password is invalid.
foreach (var err in errs)
	Console.WriteLine(err.ErrorMessage);
```