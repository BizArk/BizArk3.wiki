To make your console application more visually appealing and help make important information stand out a little better, BaCon uses different colors to display different pieces of information. However, not everybody uses black as their console background color. To support this, BaCon provides 2 default themes, light and dark. The dark theme is automatically selected when the console background is a dark color and the light theme is automatically selected when the console background is a light color. 

BaCon uses the theme to display a number of pieces of information, including the header information, help text, errors, and logging messages. You will find properties on the theme that correspond to each item that uses something other than the default foreground color. Take a look at the [class reference](BaCBizArk.ConsoleApp.Themes.BaConTheme) to see all the properties that can be customized.

You can customize the theme by either creating an entirely new theme and setting BaCon.Theme or by changing the colors of the current theme.

**Example of customizing current theme**

```c#
static void Main(string[] args)
{
	BaCon.Theme.AppTitleColor = ConsoleColor.Green;
	BaCon.Start<SampleConsoleApp>();
}
```

**NOTE:** Make sure the theme is initialized in Main before logging any messages or starting the console application.
