[Back to BizArk.Core.Data.BaObject](BizArk.Core.Data.BaObject)

Uses DataAnnotations to validate the properties of the object.

`public ValidationResult[] Validate(bool changedOnly = true)`
* `bool changedOnly` - Only validates changed fields.

NOTE: Validation rules are derived from the schema object where possible. Additional validation rules can be added on the BaField object. See [BizArk.Core.Data.BaObject Validation](BizArk.Core.Data.BaObject-Validation) for more information about validation.
