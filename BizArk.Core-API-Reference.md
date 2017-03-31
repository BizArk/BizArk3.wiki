[![NuGet](https://img.shields.io/nuget/v/BizArk.Core.svg)](https://www.nuget.org/packages/BizArk.Core)

BizArk.Core contains classes to help build line-of-business applications.

## BizArk.Core.Collections
* **HashList** Represents a generic collection of key/value pairs. The enumerator returns the values in the order assigned.

## BizArk.Core.Convert
* **ConvertEx** This class provides the ability to convert types beyond what is provided by System.Convert.

## BizArk.Core.Convert.Strategies
* **IConvertStrategy** Interface used to convert a value from one type to another.

## BizArk.Core.Data
* **BaField** Contains the value and other information about a field.
* **BaFieldList** List of BizArk fields.
* **BaObject** An object that can be used as dynamic. Provides a property bag implementation as well as keeps track of what fields are modified for efficient updates.
* **BaObjectOptions** Options for the BaObject.
* **BaValidatorList** List of validation attributes for validating BaFields.
