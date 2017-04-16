[Back to BizArk.ConsoleApp API Reference](BizArk.ConsoleApp-API-Reference)

Attribute that can be applied to a command-line object to provide some additional information. Sending in an instance of CmdLineOptions to the parser will override these values.

## Properties
* `public string[] DefaultArgNames { get; set; }` -  Gets or sets the names/aliases of the default properties for the command-line.
* `public string ArgumentPrefix { get; set; }` -  Gets or sets the string used to identify argument names. Default value is '/'.
* `public StringComparison Comparer { get; set; }` -  Gets or sets the rule for comparing the names/aliases. Default value is OrdinalIgnoreCase.
* `public string AssignmentDelimiter { get; set; }` -  Gets or sets the delimiter between the argument name and its value. Default value is null (name/value pairs are sent in as individual arguments).
* `public string ArraySeparator { get; set; }` -  Gets or sets array elements separator. Default value is null (values sent in as individual arguments).
