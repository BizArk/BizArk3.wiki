[Back to BizArk.Core API Reference](BizArk.Core-API-Reference)

Provides helper methods for working with fonts. Supports installed fonts as well as embedded fonts and non-installed font files.

NOTE: It seems this is not working (at least not in the unit test). This did come from production code that was confirmed to work (at least years ago when I first wrote this). I know that PrivateFontCollection can be picky about what fonts are supported, so it is possible it is just the fonts I tried. If it works for you, let me know what font you used so I can see if I can get the unit test working.

## Static Methods
* `public static void RegisterFont(byte[] font)` - Register a font from a byte array. Useful when embedding fonts as a resource in your project.
* `public static void RegisterFont(string fontFilePath)` - Register a font from a file.
* `public static FontFamily[] GetAllFamilies()` - Returns all of the installed and custom font families that are available.
* `public static FontFamily GetFamily(string family)` - Gets the FontFamily based on the name.
* `public static Font Create(string family, float emSize, FontStyle style = FontStyle.Regular, GraphicsUnit unit = GraphicsUnit.Pixel)` - Creates a font. Caller is responsible for disposing of the font. Will create any installed font or custom fonts that were registered with this class.

## Examples
```c#
FontUtil.RegisterFont(My.Resources.Spirax_Regular);
var fontName = "Spirax";
var fontSize = 40;

using (var myfont = FontUtil.Create(fontName, fontSize, FontStyle.Regular, GraphicsUnit.Point))
using (var bmp = new Bitmap(500, 500))
using (var g = Graphics.FromImage(bmp))
{

	// Write the text to the image.
	g.DrawString("Hello World", myfont, Brushes.Black, 10, 10);
	
	// Open the image in default application (using BizArk.Core.Extensions.ImageExt)
	bmp.Open();
}
```
