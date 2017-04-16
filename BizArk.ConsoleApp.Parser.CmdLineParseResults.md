[Back to BizArk.ConsoleApp API Reference](BizArk.ConsoleApp-API-Reference)

The results from parsing command-line arguments.

## Constructors
* `public CmdLineParseResults(CmdLineOptions options)`

## Properties
* `public CmdLineOptions Options { get; }` -  Gets the options used to generate the results.
* `public CmdLinePropertyBag Properties { get; }` -  Gets the properties that are part of the command-line object.
* `public string[] Errors { get; }` -  Gets the parse errors.
* `public string Title { get; }` -  Gets the title of the console application.
* `public string Description { get; }` -  Gets the description of the console application.
* `public string ApplicationFileName { get; }` -  Gets the file name of the console application.
* `public string Copyright { get; }` -  Gets the copyright notice of the console application.
