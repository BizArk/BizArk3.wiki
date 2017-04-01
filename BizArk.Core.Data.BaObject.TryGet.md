[Back to BizArk.Core.Data.BaObject](BizArk.Core.Data.BaObject)

Tries to get the value. Returns true if the value is in the object or if strict is false.

`public bool TryGet(string fldName, out object result)`  
* `string fldName` - Name of the field to get.
* `out object result` - The value contained in the field. Value will be null if the field is not found and strict is false.
