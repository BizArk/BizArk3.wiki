[Back to BizArk.ConsoleApp API Reference](BizArk.ConsoleApp-API-Reference)

Logs messages to a file.

## Constructors
* `public BaConFileLogger(string filePath)`

## Properties
* `public string FilePath { get; set; }` - Gets and sets the file path to append the log to.


## Methods
* `public override void WriteLogMessage(BaConLogLevel level, string msg, Exception ex)` -  Appends the log message to a file. Creates the file if it doesn't exist.
