[Back to BizArk.ConsoleApp API Reference](BizArk.ConsoleApp-API-Reference)

Provides an easy to use mechanism to change the color of the console, and then put it back when you are done.

## Interfaces
* IDisposable

## Constructors
* `public BaConColor(ConsoleColor? foreground, ConsoleColor? background = null)`

## Properties
* `public ConsoleColor OrigForegroundColor { get; }` - Gets the foreground color of the console before changing it.
* `public ConsoleColor ForegroundColor { get; }` - Gets the foreground console color being used.
* `public ConsoleColor OrigBackgroundColor { get; }` - Gets the background color of the console before changing it.
* `public ConsoleColor BackgroundColor { get; }` - Gets the background console color being used.

## Static Methods
* `public static BaConColor Black()` - Changes the console text to Black.
* `public static BaConColor DarkBlue()` - Changes the console text to DarkBlue.
* `public static BaConColor DarkGreen()` - Changes the console text to DarkGreen.
* `public static BaConColor DarkCyan()` - Changes the console text to DarkCyan.
* `public static BaConColor DarkRed()` - Changes the console text to DarkRed.
* `public static BaConColor DarkMagenta()` - Changes the console text to DarkMagenta.
* `public static BaConColor DarkYellow()` - Changes the console text to DarkYellow.
* `public static BaConColor Gray()` - Changes the console text to Gray.
* `public static BaConColor DarkGray()` - Changes the console text to DarkGray.
* `public static BaConColor Blue()` - Changes the console text to Blue.
* `public static BaConColor Green()` - Changes the console text to Green.
* `public static BaConColor Cyan()` - Changes the console text to Cyan.
* `public static BaConColor Red()` - Changes the console text to Red.
* `public static BaConColor Magenta()` - Changes the console text to Magenta.
* `public static BaConColor Yellow()` - Changes the console text to Yellow.
* `public static BaConColor White()` - Changes the console text to White.
* `public static BaConColor Reverse()` - Reverses the current foreground and background colors.
* `public static BaConColor Highlight()` - Changes the background color to yellow and the foreground to black.
* `public static BaConColor Error()` - Changes the background color to red and the foreground to white.

## Example
```c#
using (var clr = new BaConColor(ConsoleColor.Blue, ConsoleColor.White))
{
	// Prints " Hello World " in blue on a white background.
	Console.WriteLine(" Hello World! ");
}
```
