[Back to BizArk.Core API Reference](BizArk.Core-API-Reference)

Provides extension methods for processing Xml.

## Static Methods
* `public static string GetString(this XmlNode node, string name)` - Gets a string from an attribute or node.
* `public static string GetString(this XmlNode node, string name, string dfltVal)` - Gets a string from an attribute or node.
* `public static int GetInt(this XmlNode node, string name)` - Gets an integer from an attribute or node.
* `public static int GetInt(this XmlNode node, string name, int dfltVal)` - Gets an integer from an attribute or node.
* `public static XmlAttribute SetAttributeValue(this XmlNode node, string name, object value)` - Sets the value of the attribute to the given value. Creates the attribute if it doesn't exist. Uses ConvertEx to convert value to a string.
* `public static XmlElement SetElementValue(this XmlNode node, string name, object value)` - Sets the value of the named element to the given value. Creates the element if it doesn't exist. Uses ConvertEx to convert value to a string.
