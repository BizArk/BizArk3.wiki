[Back to BizArk.Core API Reference](BizArk.Core-API-Reference)

BaFieldList is used by BaObject to store the fields in the object.

## Interfaces Implemented
* `IReadOnlyList<BaField>` - Allows the object to be treated as a list, but it cannot be modified.

## Properties
* `public BaObject Object { get; }` - Gets the BaObject associated with this field list.
* `public BaField this[string fldName] { get; }` - Gets the field with the given name.
* `public BaField this[int index] { get; }` - Gets the field at the given index.
* `public int Count { get; }` - Gets the number of fields in the list.

## Methods
* `public bool ContainsField(string fldName)` - Determines if the field exists in the list.
* `public IEnumerator<BaField> GetEnumerator()` - Gets the enumerator for the fields.
