[Back to BizArk.ConsoleApp API Reference](BizArk.ConsoleApp-API-Reference)

Command-line argument attribute for BaCon apps.

## Constructors
* `public CmdLineArgAttribute()`
* `public CmdLineArgAttribute(string alias)`

## Properties
* `public string[] Aliases { get; set; }` -  Gets or sets a list of aliases to use for the command-line property.
* `public bool ShowInHelp { get; set; }` -  Gets or sets a flag that determines if the property will be displayed in the help.
* `public bool ShowDefaultValue { get; set; }` -  Gets or sets a value that determines if the default value is displayed in the help.
* `public bool ShowInUsage { get; set; }` -  Gets or sets a value that determines if the property is displayed in the usage.
