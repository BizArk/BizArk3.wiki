BaCon provides a very simple, easy to use, and customizable logging platform. By default, when you use the BaCon logging methods, you will get automatic colored output on the console. BaCon also supports a simple file logger. 

**NOTE:** The BaCon logging libraries are not intended to compete with more robust logging libraries that are available (such as [NLog](http://nlog-project.org/)). It is only designed to help support simple logging in console applications. If you do use a more robust logging platform, you can create a custom logger with only a few lines of code to send BaCon log messages to the platform of your choice.

**Basic Example**

Example of BaCon logging. There is no additional code or configuration necessary to get colored output in your console.
```c#
static void Main(string[] args)
{
	BaCon.Trace("This is a Trace.");
	BaCon.Debug("This is a Debug.");
	BaCon.Info("This is a Info.");
	BaCon.Warn("This is a Warn.");
	BaCon.Error("This is a Error.");
	BaCon.Fatal("This is a Fatal.");
}
```

# Configuration

BaCon logging does not use external configuration files. What little configuration is supported is all done in code.

You can add/remove loggers by simply making changes to the `BaCon.Loggers` list. 

```c#
static void Main(string[] args)
{
	BaCon.Loggers.Clear();
	BaCon.Loggers.Add(new MySuperLogger());
}
```

All loggers support filtering by log level. For example, if you want to filter the logging so it only displays Info and higher messages, simply set the `MinLogLevel` of the logger to `BaConLogLevel.Info`.

```c#
static void Main(string[] args)
{
	BaCon.UseLogger<BaConConsoleLogger>(BaConLogLevel.Info); // Simplest way to add/update logger.
	BaCon.Trace("This is a Trace."); // Won't display
	BaCon.Debug("This is a Debug."); // Won't display
	BaCon.Info("This is a Info."); // Displayed
	BaCon.Warn("This is a Warn."); // Displayed
	BaCon.Error("This is a Error."); // Displayed
	BaCon.Fatal("This is a Fatal."); // Displayed
}
```

# File Logger

The BaConFileLogger simply appends log messages to the file you provide. If the file doesn't exist, it will be created. 

```c#
static void Main(string[] args)
{
	// Logs to a new file every day.
	BaCon.UseFileLogger($"MyLog_{DateTime.Today:yyyy-mm-dd}.txt", BaConLogLevel.Info);
}
```

**NOTE:** You will need to have a plan to deal with excessive numbers of log files.

# Formatting Messages

Any logger that inherits from `BaConFormattedLogger` supports [StringTemplate](BizArk.Core.Util.StringTemplate) formatting.

`BaConFormattedLogger.MessageTemplate` supports the following replacements:

* `Message`: This is where the `msg` argument is placed.
* `Level`: This is where the `level` argument is placed.
* `Now`: Replaced by `DateTime.Now`. This supports the same formatting options as string interpolation. Ex: `$"{DateTime.Now:hh:mm:ss}"`
* `ProcessID`: The ID of the process that is running. `Process.GetCurrentProcess().Id`
* `ThreadID`: The ID of the thread that is running. `Thread.CurrentThread.ManagedThreadId`

BaCon logging also supports logging exceptions. There are 2 template properties for exceptions, `BaConFormattedLogger.ErrorTemplate1` and `BaConFormattedLogger.ErrorTemplateN`. `ErrorTemplate1` is for the exception that was passed into the logging method. `ErrorTemplateN` is for any inner exceptions that were found.

The `ErrorTemplate` methods support the following replacements:

* `ExceptionMsg`: This is where the `ex.Message` is placed.
* `StackTrace`: This is where the `ex.StackTrace` is placed.
* `ExceptionType`: This is where the `ex.GetType().FullName` is placed.
* `Level`: This is where the `level` argument is placed.
* `Now`: Replaced by `DateTime.Now`. This supports the same formatting options as string interpolation. Ex: `$"{DateTime.Now:hh:mm:ss}"`
* `ProcessID`: The ID of the process that is running. `Process.GetCurrentProcess().Id`
* `ThreadID`: The ID of the thread that is running. `Thread.CurrentThread.ManagedThreadId`

# Custom Loggers

BaCon logging supports creating custom loggers. Creating a custom logger is as simple as creating a class that inherits from `BaConLogger` and overriding the `WriteLogMessage` method. Do whatever you need to do to log your message.

**Create a custom logger:**
```c#
public class MyFancyLogger : BaConLogger
{
	public override void WriteLogMessage(BaConLogLevel level, string msg, Exception ex)
	{
		Console.WriteLine(msg);
	}
}
```

**Using your custom logger:**
```c#
static void Main(string[] args)
{
	BaCon.Loggers.Clear();
	BaCon.Loggers.Add(new MyFancyLogger());
	//BaCon.UseLogger<MyFancyLogger>(BaConLogLevel.Info); // This would also work if the logger has a default ctor.
}
```

# Theme Support

`BaConConsoleLogger` uses `BaConTheme` for color support. You can [create your own theme](Console-Theme) if you wish to change the colors that `BaConConsoleLogger` uses to output log messages.
