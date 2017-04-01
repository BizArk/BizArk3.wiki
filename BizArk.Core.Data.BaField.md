[Back to BizArk.Core API Reference](BizArk.Core-API-Reference)

BaField contains the information for a field in [BaObject](BizArk.Core.Data.BaObject).

## Properties
* `public BaObject Object { get; }` - Get the object this field belongs to.
* `public string Name { get; }` - Gets the name of the field.
* `public object Value { get; set; }` - Gets or sets the value of the field.
* `public object DefaultValue { get; set; }` - Gets or sets the default value for the field. IsChanged is true if the default differs from Value. DefaultValue is returned if getting the value and it is not set.
* `public bool IsSet { get; }` - Gets a flag that determines if the value is set or not.
* `public bool IsChanged { get; }` - Gets a flag that determines if the field has been modified from it's default value.
* `public Type FieldType { get; }` - Gets the data type for the field.
* `public BaValidatorList Validators { get; }` - Gets the list of validation attributes for this field.
