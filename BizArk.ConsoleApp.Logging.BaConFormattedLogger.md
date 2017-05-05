[Back to BizArk.ConsoleApp API Reference](BizArk.ConsoleApp-API-Reference)

Base class for handling formatted log messages.

## Properties
* `public string MessageTemplate { get; set; }` - Gets or sets the format to use for the message. Uses StringTemplate for formatting. Supports the following replacements: Message, Now, Level, ProcessID, ThreadID.
* `public string ErrorTemplate1 { get; set; }` - Gets or sets the format to use for the first exception. Uses StringTemplate for formatting. Supports the following replacements: ExceptionMsg, StackTrace, ExceptionType, Now, Level, ProcessID, ThreadID.
* `public string ErrorTemplateN { get; set; }` - Gets or sets the format to use for inner exceptions. Set to null to not display them. Uses StringTemplate for formatting. Supports the following replacements: ExceptionMsg, StackTrace, ExceptionType, Now, Level, ProcessID, ThreadID.


## Methods
* `protected virtual string FormatMessage(BaConLogLevel level, string msg, Exception ex)` - Formats the log message.
* `protected virtual string FormatMessage(BaConLogLevel level, string msg)` - Applies the MessageTemplate to the message.
* `protected virtual string FormatError(BaConLogLevel level, Exception ex)` - Applies the ErrorTemplate to the exception.
