[Back to BizArk.ConsoleApp API Reference](BizArk.ConsoleApp-API-Reference)

Represents a property that can be set via the command-line.

## Properties
* `public PropertyDescriptor Property { get; }` -  Gets the PropertyInfo object associated with this CmdLine property.
* `public object CmdLineObj { get; }` -  Gets the instance of the CmdLine object that we are populating.
* `public string Name { get; }` -  The name of the command-line property.
* `public string[] Aliases { get; }` -  Gets the aliases associated with this property.
* `public Type PropertyType { get; }` -  Gets the type of the property.
* `public object Value { get; set; }` -  Gets or sets the current value for this property.
* `public bool ValueSet { get; }` -  Gets a value that determines if this property was set or not.
* `public string Description { get; }` -  Gets the description associated with the property.
* `public object DefaultValue { get; }` -  Gets the default value for this property. Used in the command-line help description. Will show any non-null value except for empty strings.
* `public bool ShowInUsage { get; }` -  Gets a value that determines if the property should be shown in the usage. Defaults to true for required properties.
* `public bool ShowInHelp { get; }` -  Gets a value that determines if the property should be shown in the help. Defaults to true if there is a description for the property (DescriptionAttribute).
* `public bool Required { get; }` -  Gets a value that determins if the property is required. Value comes from System.ComponentModel.DataAnnotations.RequiredAttribute applied to property.
