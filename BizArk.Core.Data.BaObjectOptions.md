[Back to BizArk.Core API Reference](BizArk.Core-API-Reference)

Options for [BaObject](BizArk.Core.Data.BaObject).

## Constructors
* [`public BaObjectOptions() : this(false, null)`](BizArk.Core.Data.BaObjectOptions.ctor)
* [`public BaObjectOptions(bool strict) : this(strict, null)`](BizArk.Core.Data.BaObjectOptions.ctor)
* [`public BaObjectOptions(object schema) : this(false, schema)`](BizArk.Core.Data.BaObjectOptions.ctor)
* [`public BaObjectOptions(bool strict, object schema)`](BizArk.Core.Data.BaObjectOptions.ctor)


## Properties
* `public bool StrictGet { get; set; }` - Gets or sets a flag that determines if getting a field value is strict or not. If strict and the field doesn't exist, an exception is thrown.
* `public bool StrictSet { get; set; }` - Gets or sets a flag that determines if setting a field value is strict or not. If strict and the field doesn't exist, an exception is thrown.
* `public object Schema { get; set; }` - Gets or sets the object that contains properties that will be used to initialize the fields of the object. Can be a DataRow, IDataReader, or POCO.
