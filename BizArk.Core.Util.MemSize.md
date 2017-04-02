[Back to BizArk.Core API Reference](BizArk.Core-API-Reference)

This class represents the size for memory on a computer.

There are two standards for calculating size. One standard uses base 1024 and the other uses base 1000.

The base 1024 standard is called IEC and is the basic one that most software developers understand and use. To convert you multiply the higher order number by 1024 to get the lower order number (eg, 1 KiB = 1024 bytes). Due to widespread confusion in the retail industry, this is no longer the standard for memory size and the prefixes associated with them are now changed to be KiB, MiB, GiB, and TiB.

The base 1000 standard is called SI and is easier to understand by the consumer market. To convert you mutiply the higher order number by 1000 to get the lower order number (eg, 1 KB = 1000 bytes). The prefixes for these are KB, MB, GB, and TB.

For more information on this, see http://en.wikipedia.org/wiki/Binary_prefix.

## Static Properties
* `public static readonly MemSize Zero` - Represents a 0 byte memory size.

## Static Methods
* `public static string GetString(long totalBytes)` - Returns a string representation of the size. 
* `public static string GetString(long totalBytes, string format)` - Returns a string representation of the size. 

## Interfaces
* `IFormattable` - Allows supplying format strings to control how the MemSize will look when using string.Format and other built-in formatting functions in .Net.

## Constructors
* `public MemSize(long totalBytes)`

## Properties
* `public long TotalBytes { get; }` - Gets the total number of bytes for this MemSize.
* `public double TotalKilobytes { get; }` - Gets the total number of Kilobytes (SI, x1000) for this MemSize.
* `public double TotalMegabytes { get; }` - Gets the total number of Megabytes (SI, x1000) for this MemSize.
* `public double TotalGigabytes { get; }` - Gets the total number of Gigabytes (SI, x1000) for this MemSize.
* `public double TotalTerabytes { get; }` - Gets the total number of Terabytes (SI, x1000) for this MemSize.
* `public double TotalKibibytes { get; }` - Gets the total number of Kibibytes (IEC, x1024) for this MemSize.
* `public double TotalMebibytes { get; }` - Gets the total number of Mebibytes (IEC, x1024) for this MemSize.
* `public double TotalGibibytes { get; }` - Gets the total number of Gibibytes (IEC, x1024) for this MemSize.
* `public double TotalTebibytes { get; }` - Gets the total number of Tebibytes (IEC, x1024) for this MemSize.

## Methods
* `public override string ToString()` - Returns a string representation of the size. 
* `public string ToString(string format)` - Returns a string representation of the size. 
* `public string ToString(string format, IFormatProvider formatProvider)` - Returns a string representation of the size. 

## Operators
* `public static implicit operator long(MemSize sz)` - Converts a MemSize to a long by returning the total number of bytes.
* `public static implicit operator MemSize(long numBytes)` - Converts a long that represents a number of bytes to a MemSize.

## Formatting MemSize
There are a few methods used for formatting the value as a string. These can take a format string to tell MemSize how the value should be displayed.

| Format | Description |
|--------|-------------|
| IEC | Base 1024. Automatically determines which designator to use. (default) |
| IEC* | IEC value, but uses the SI designator (eg, 2MB) |
| SI | Base 1000. Automatically determines which designator to use. |
| KB | Base 1000. Formatted value of TotalKilobytes. |
| MB | Base 1000. Formatted value of TotalMegabytes. |
| GB | Base 1000. Formatted value of TotalGigabytes. |
| TB | Base 1000. Formatted value of TotalTerabytes. |
| KiB | Base 1024. Formatted value of TotalKibibytes. |
| KiB* | Base 1024. Formatted value of TotalKibibytes. Uses KB. |
| MiB | Base 1024. Formatted value of TotalMebibytes. |
| MiB* | Base 1024. Formatted value of TotalMebibytes. Uses MB. |
| GiB | Base 1024. Formatted value of TotalGibibytes. |
| GiB* | Base 1024. Formatted value of TotalGibibytes. Uses GB. |
| TiB | Base 1024. Formatted value of TotalTebibytes. |
| TiB* | Base 1024. Formatted value of TotalTebibytes. Uses TB. |

## Examples
The following example assumes that File.txt is 3,456 bytes.
```c#
var fi = new FileInfo(@"C:\Path\To\My\File.txt");
var mem = new MemSize(fi.Length);

// Prints "File Size: 3.4 KiB"
Console.WriteLine($"File Size: {mem}");

// Prints "File Size: 3.5 KB"
Console.WriteLine($"File Size: {mem:KB}");
```
