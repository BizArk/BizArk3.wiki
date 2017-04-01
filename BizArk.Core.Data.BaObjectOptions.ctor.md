[Back to BizArk.Core.Data.BaObjectOptions](BizArk.Core.Data.BaObjectOptions)

BaObjectOptions are used to determine how BaObject will work. A single instance of the options can be used for multiple BaObject instances.

## Overrides
* `public BaObjectOptions()`
* `public BaObjectOptions(bool strict)`
	* `bool strict` - Sets both StrictGet and StrictSet to this value.
* `public BaObjectOptions(object schema)`
	* `object schema` - An object that contains properties that will be used to initialize the fields of the object. Can be a DataRow, IDataReader, or POCO.
* `public BaObjectOptions(bool strict, object schema)`
	* `bool strict` - Sets both StrictGet and StrictSet to this value.
	* `object schema` - An object that contains properties that will be used to initialize the fields of the object. Can be a DataRow, IDataReader, or POCO.
