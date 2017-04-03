[Back to BizArk.Core API Reference](BizArk.Core-API-Reference)

Provides a way to format a string using named parameters instead of positional parameters. 

C# provides [string interpolation](https://msdn.microsoft.com/en-us/library/dn961160.aspx) which is very similar and is my preferred method of formatting strings, however, it only works with string literals. The StringTemplate class allows you to use something that is similar to string interpolation on templates brought in from a file or database.

String templates convert the values object into a Property Bag and works with that. This means anything that can be converted to a Property Bag will work as a data source for string templates. This includes IDataReader, DataRow, POCO, etc.

## Constructors
* `public StringTemplate(string template)`

## Properties
* `public string Template { get; }` - Gets the template string.
* `public string[] ArgNames { get; }` - Gets the names for the arguments.
* `public string Format(object values)` - Gets the formatted string.


## Methods
* `public override string ToString()` - Gets the template.
* `public static string Format(string template, object values)` - Format a string template with the given values.

## StringTemplate Syntax
String templates work similar to string interpolation, but there are some limitations. String templates only support simple property gets in the formatting expression. You cannot call a method or use any other kind of code in the expression.

Example: ~~`"Hello {GetFirstName()}!"`~~ (does not work)  
Example: ~~`"Hello {(firstName ?? "Unknown")}"`~~ (does not work)

String templates do support arbitrary object graphs via [ObjectDictionary](BizArk.Core.Util.ObjectDictionary). This means you can use complex property paths in the string template.

Example: `"Hello {Contacts[0].FirstName}!"`

Formatting expressions can include any format specifiers that are supported by the data type. 

Example: `"There were {numberAttendees:N0} at the concert."`

## Behind the Scenes
It might be useful to understand what StringTemplate does behind the scenes to know how to best use it. Basically the template is parsed and turned into a regular format string (eg, `"Hello {name}"` becomes `"Hello {0}"`). When you want to retrieve a formatted string, the values that are specified in the template are placed into a list of values and sent to `string.format()`. If you use a format specifier, it is simply left in place (eg, `"{myNbr:N3}"` becomes `"{0:N3}"`).

**Example:**  
Template: "Hello {name}. You have a credit of {creditAmt:C}."  
Becomes: `string.format("Hello {0}. You have a credit of {1:C}.", propBag["name"], propBag["creditAmt"]);`  

## Examples
This example uses [FormatExt.Tmpl](BizArk.Core.Extensions.FormatExt) which is a shortcut for processing a template.
```c#
var template = @"
Date: {Sent:d}
Revision: {Revision:N0}

{Greeting} {RecipientName} {RecipientID:N0},
Thank you for reading this letter.

Sincerely,
{RepresentativeName}
";
var letter = template.Tmpl(new
{
	Sent = DateTime.Now,
	Greeting = "Salutations",
	RecipientName = "Johnny",
	RecipientID = 1234,
	Revision = 42,
	RepresentativeName = "The Borg"
});

Console.WriteLine(letter);
```
Prints:
```
Date: 4/2/2017
Revision: 42

Salutations Johnny 1,234,
Thank you for reading this letter.

Sincerely,
The Borg
```