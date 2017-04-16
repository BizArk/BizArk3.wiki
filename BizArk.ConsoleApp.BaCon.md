[Back to BizArk.ConsoleApp API Reference](BizArk.ConsoleApp-API-Reference)

Static class that provides utility methods for working with the console and BaCon apps.

## Static Properties
* `public static ConsoleColor? AppDescriptionColor { get; set; }` -  Gets or sets the color used to display the app description. A null will use the default console text color.
* `public static ConsoleColor? AppTitleColor { get; set; }` -  Gets or sets the color used to display the app title. A null will use the default console text color.
* `public static byte ConsoleTabWidth { get; set; }` -  Gets or sets the width of the TAB in the console. Defaults to 8. Needed for word wrap. However, it is recommended that you do not put TABs in your text since it might not look the way you want it.
* `public static int ConsoleWidth { get; set; }` -  Gets or sets the width of the console to use when writing the line. Set to null (the default) to use Console.WindowWidth.
* `public static ConsoleColor? ErrorColor { get; set; }` -  Gets or sets the color used to display the error message. A null will use the default console text color.
* `public static string ErrorMessageTitle { get; set; }` -  Gets or sets the title used above the error message.
* `public static TextWriter Out { get; set; }` -  Gets or sets the output stream. If null, defaults to Console.Out.
* `public static ConsoleColor? RequiredArgColor { get; set; }` -  Gets or sets the color used to display a required argument. A null will use the default console text color.
* `public static ConsoleColor? StandardArgColor { get; set; }` -  Gets or sets the color used to display a non-required argument. A null will use the default console text color.
* `public static ConsoleColor? UsageColor { get; set; }` -  Gets or sets the color used to display the usage description. A null will use the default console text color.

		
## Static Methods
* [`public static CmdLineParseResults<T> ParseArgs<T>(CmdLineOptions options = null) where T : new()`](BizArk.ConsoleApp.BaCon.CmdLineParseResults) -  Parses the default command-line arguments, retrieved from Environment.GetCommandLineArgs() (ignores the first argument which is the path). Also supports Click-Once deployed URL arguments.
* [`public static CmdLineParseResults<T> ParseArgs<T>(IEnumerable<string> args, CmdLineOptions options = null) where T : new()`](BizArk.ConsoleApp.BaCon.CmdLineParseResults) -  Parses the supplied command-line arguments.
* [`public static CmdLineParseResults<T> ParseArgs<T>(string queryString, CmdLineOptions options = null) where T : new()`](BizArk.ConsoleApp.BaCon.CmdLineParseResults) -  Parses a querystring as command-line arguments. Useful for Click-Once apps that are started from a URL.
* [`public static void WriteError(Exception ex)`](BizArk.ConsoleApp.BaCon.WriteError) -  Displays the exception to the console.
* [`public static void WriteHelp(CmdLineParseResults results)`](BizArk.ConsoleApp.BaCon.WriteHelp) -  Displays the help for the command-line object.
* [`public static void WriteLine(string value = null, ConsoleColor? color = null, string indent1 = "", string indentN = "")`](BizArk.ConsoleApp.BaCon.WriteLine) -  Writes the value to the console using the given options.

