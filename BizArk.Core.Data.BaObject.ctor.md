[Back to BizArk.Core.Data.BaObject](BizArk.Core.Data.BaObject)

Creates an instance of BaObject.

## Overrides
* `public BaObject(bool strict, object schema = null)`
	* `bool strict` - If true, only fields added (schema or Add()) can be set or retrieved. If false, getting a field that doesn't exist returns null and setting a field that doesn't exist automatically adds it.
	* `object schema` - An object that contains properties that will be used to initialize the fields of the object. Can be a BaObject, DataRow, DataTable, IDataReader, or POCO.
* `public BaObject(BaObjectOptions options = null)`
	* `BaObjectOptions options` - The options used to setup the BaObject. [See BaObjectOptions](BizArk.Core.Data.BaObjectOptions)

The schema will automatically add any fields that are available to be set. Where possible, validation rules will be derived from the schema object. For example, DataRow and DataTable can get required and max length validators from the DataColumn object.