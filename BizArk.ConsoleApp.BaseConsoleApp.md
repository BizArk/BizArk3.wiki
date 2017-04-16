[Back to BizArk.ConsoleApp API Reference](BizArk.ConsoleApp-API-Reference)

A base class that can be used so developers don't have to implement all the methods.

## Interfaces
* IConsoleApp

## Properties
* `bool Wait { get; }` -  Gets a value that determines if the process should pause before exiting.
* `bool Help { get; }` -  Gets a value that determines if help text should be displayed instead of running the console app.

## Methods
* `int Start();` -  The method to call to start running the console application.
* `bool Error(Exception ex);` -  Called if an exception is raised. Return true to indicate the error is handled. If handled, the BaCon object won't display help or set the ExitCode.
