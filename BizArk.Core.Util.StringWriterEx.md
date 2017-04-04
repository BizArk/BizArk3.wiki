[Back to BizArk.Core API Reference](BizArk.Core-API-Reference)

Implements a System.IO.TextWriter for writing information to a string. The information is stored in an underlying System.Text.StringBuilder.

## Constructors
* `public StringWriterEx(Encoding encoding)`
* `public StringWriterEx(StringBuilder sb, Encoding encoding)`

## Properties
* `public override Encoding Encoding { get; }` - Gets the System.Text.Encoding in which the output is written.
