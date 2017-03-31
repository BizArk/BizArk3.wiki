Provides easy access to information about the currently running application.

## Static Properties
* **bool ClickOnceDeployed { get; }** - Gets a value that determines if the application was deployed via ClickOnce.
* **string ClickOnceUrl { get; }** - Gets the URL used for click-once deployed apps.
* **string Company { get; }** - Gets the company name of the executing assembly from AssemblyCompanyAttribute.
* **string Copyright { get; }** - Gets the copyright of the executing assembly from AssemblyCopyrightAttribute.
* **string Description { get; }** - Gets the description of the executing assembly from AssemblyDescriptionAttribute.
* **string ExeName { get; }** - Gets the just the name of the exe (without the extension).
* **string ExePath { get; }** - Gets the path the the executing assembly.
* **string Product { get; }** - Gets the product name of the executing assembly from AssemblyProductAttribute.
* **string Title { get; }** - Gets the title of the executing assembly from AssemblyTitleAttribute.
* **string Trademark { get; }** - Gets the trademark of the executing assembly from AssemblyTrademarkAttribute.
* **Version Version { get; }** - Gets the version of the executing assembly.

## Static Methods
