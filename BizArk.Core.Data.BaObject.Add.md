[Back to BizArk.Core.Data.BaObject](BizArk.Core.Data.BaObject)

Adds the field to the object.

## Overrides
* `public BaField Add<T>(string fldName, T dflt)`
	* `<T>` - The datatype for the field.
	* `string fldName` - Name of the field.
	* `T dflt` - Default value for the field. Used to determine if the field has changed.
* `public BaObject(BaObjectOptions options = null)`
	* `string fldName` - Name of the field.
	* `Type fldType` - The datatype for the field.
	* `object dflt` - Default value for the field. Used to determine if the field has changed.
