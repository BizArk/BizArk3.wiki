[Back to BizArk.Core API Reference](BizArk.Core-API-Reference)

Provides easy access to information about the currently running application.

## Static Properties
* `public static bool ClickOnceDeployed { get; }` - Gets a value that determines if the application was deployed via ClickOnce.
* `public static string ClickOnceUrl { get; }` - Gets the URL used for click-once deployed apps.
* `public static string Company { get; }` - Gets the company name of the executing assembly from AssemblyCompanyAttribute.
* `public static string Copyright { get; }` - Gets the copyright of the executing assembly from AssemblyCopyrightAttribute.
* `public static string Description { get; }` - Gets the description of the executing assembly from AssemblyDescriptionAttribute.
* `public static string ExeName { get; }` - Gets the just the name of the exe (without the extension).
* `public static string ExePath { get; }` - Gets the path the the executing assembly.
* `public static string Product { get; }` - Gets the product name of the executing assembly from AssemblyProductAttribute.
* `public static string Title { get; }` - Gets the title of the executing assembly from AssemblyTitleAttribute.
* `public static string Trademark { get; }` - Gets the trademark of the executing assembly from AssemblyTrademarkAttribute.
* `public static Version Version { get; }` - Gets the version of the executing assembly.


## Static Methods
* [`public static void CleanTempDirectory()`](BizArk.Core.Application.CleanTempDirectory) - Removes the temp directory for this application.
* [`public static string GetPath(string relativePath)`](BizArk.Core.Application.GetPath) - Returns an absolute path relative to the ExePath.
* [`public static string GetTempPath()`](BizArk.Core.Application.GetTempPath) - Gets the path to the temporary directory for this application. This is a subdirectory off of the system temp directory.

