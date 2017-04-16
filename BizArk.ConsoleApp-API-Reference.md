BizArk.ConsoleApp contains classes to help build command-line applications.

[![NuGet](https://img.shields.io/nuget/v/BizArk.Core.svg)](https://www.nuget.org/packages/BizArk.Core)

## BizArk.ConsoleApp
* **[BaCon](BizArk.ConsoleApp.BaCon)** - Static class that provides utility methods for working with the console and BaCon apps.
* **[BaConColor](BizArk.ConsoleApp.BaConColor)** - Provides an easy to use mechanism to change the color of the console, and then put it back when you are done.
* **[BaConStartOptions](BizArk.ConsoleApp.BaConStartOptions)** - Start options for BaCon apps.
* **[CmdLineArgAttribute](BizArk.ConsoleApp.CmdLineArgAttribute)** - Command-line argument attribute for BaCon apps.
* **CmdLineException** - Base exception thrown for command-line parsing errors.
* **CmdLineArgException** - Exception with a specific property.
* **[CmdLineOptions](BizArk.ConsoleApp.CmdLineOptions)** - Command-line options for BaCon apps.
* **[CmdLineOptionsAttribute](BizArk.ConsoleApp.CmdLineOptionsAttribute)** - Attribute that can be applied to a command-line object to provide some additional information. Sending in an instance of CmdLineOptions to the parser will override these values.
* **[IConsoleApp](BizArk.ConsoleApp.IConsoleApp)** - Interface used by BaCon to manage a conole app.
* **[BaseConsoleApp](BizArk.ConsoleApp.BaseConsoleApp)** - A base class that can be used so developers don't have to implement all the methods in IConsoleApp.

## BizArk.ConsoleApp.CmdLineHelpGenerator
* **[HelpGenerator](BizArk.ConsoleApp.CmdLineHelpGenerator.HelpGenerator)** - Generates help text for a command-line object.

## BizArk.ConsoleApp.Parser
* **[AmbiguousNameException](BizArk.ConsoleApp.Parser.AmbiguousNameException)** - Exception raised when there are multiple arguments that match the name.
* **[CmdLineParseResults](BizArk.ConsoleApp.Parser.CmdLineParseResults)** - The results from parsing command-line arguments.
* **[CmdLineParseResults<T>](BizArk.ConsoleApp.Parser.CmdLineParseResults)** - Typed results from parsing command-line arguments.
* **[CmdLineProperty](BizArk.ConsoleApp.Parser.CmdLineProperty)** - Represents a property that can be set via the command-line.
* **[CmdLinePropertyBag](BizArk.ConsoleApp.Parser.CmdLinePropertyBag)** - Collection of CmdLineProperty objects for a command-line object.
