[Back to BizArk.ConsoleApp API Reference](BizArk.ConsoleApp-API-Reference)

Collection of CmdLineProperty objects for a command-line object.

## Properties
* `public CmdLineOptions Options { get; }` -  Gets the options associated with the command-line parser.
* `public CmdLineProperty this[string argName] { get; }` -  Gets the command-line property that matches the argName. Searches aliases and partial matches.
* `public int Count { get; }` -  Gets the number of properties in this collection.
* `public CmdLineProperty[] DefaultProperties { get; }` -  Gets the properties that will be set if the first arguments do not have a name.
