[Back to BizArk.Core API Reference](BizArk.Core-API-Reference)

Provides a lookup service to get the MimeType based on a file extension. The default data comes from the Mime.Types file that is included in this project and any mime types in the registry. Mime types in Mime.Types overrides any in the registry.

The Mime.Types file must be located in the same directoy as BizArk.Core.dll. This file can be updated from [Apache.org](http://svn.apache.org/viewvc/httpd/httpd/trunk/docs/conf/mime.types?revision=1752884&view=co). 

## Static Methods
* `public static void Initialize(string mimeTypes)` - Initializes the mime map from the string. Uses the same format as in the Mime.Types file.
* `public static void RegisterMimeType(string mimeType, params string[] extensions)` - Register a mime type.
* `public static string GetMimeType(string ext)` - Gets the mime type based on the extension.
