[Back to BizArk.Data API Reference](BizArk.Data-API-Reference)

Derived from `BaObject`. Provides a container for working with database tables in an ORM-like fashion.

Create strongly-typed database objects by inheriting from this class and expose the data fields as properties (see Example below).

## Constructors
* `public BaTableObject(DataTable schema, bool strict)` - Creates an instance of BaTableObject from a DataTable schema object. Schema can be retrieved using BaDatabase.GetSchema(tableName).
* `public BaTableObject(BaTableObject schema, bool strict)` - Creates an instance of BaTableObject from a previously generated BaTableObject. This allows the object to be created in code.

## Properties
* `public string TableName { get; }` - Gets the name of the table.
* `public bool IsNew { get; }` - Gets a flag that determines if the object should be inserted or updated. Returns true if any of the keys have not been set (null is allowed, but it must be intentionally set to null).
* `protected List<string> ReadonlyFields { get; }` - Gets the list of read-only fields. The fields can still be set, but they won't be included in GetChanges.

## Methods
* `public IEnumerable<BaField> GetKey()` - Gets the key that can be used to save the object.

## Example
_Strongly typed implementation of BaTableObject._

```c#
using BizArk.Core.DataAnnotations;
using BizArk.Data;
using BizArk.Data.SqlServer.BaTableExt;
using System;
using System.Data;
using System.Linq;

public class Person : BaTableObject
{

	public Person()
		: base(GetSchema(), true)
	{
		var fld = base.Fields[nameof(FirstName)];
		var validator = new CustomAttribute(value =>
		{
			var valstr = value as string;
			if (valstr == "Bart") return false;
			return true;
		});
		validator.ErrorMessage = "Name cannot be \"Bart\"";
		fld.Validators.Add(validator);
	}

	private static DataTable sSchema;
	private static DataTable GetSchema()
	{
		if (sSchema == null)
		{
			// Use a short-lived database connection so that it doesn't get caught up in any transactions.
			// Since sSchema is static, it should only need to happen once.
			using (var db = BaDatabase.Create("MyDatabase"))
			{
				sSchema = db.GetSchema("Person");
			}
		}

		return sSchema;
	}

	public int? Id
	{
		get { return (int?)base[nameof(Id)]; }
		set { base[nameof(Id)] = value; }
	}

	public string FirstName
	{
		get { return (string)base[nameof(FirstName)]; }
		set { base[nameof(FirstName)] = value; }
	}

	public string LastName
	{
		get { return (string)base[nameof(LastName)]; }
		set { base[nameof(LastName)] = value; }
	}

	public DateTime? BirthDate
	{
		get { return (DateTime?)base[nameof(BirthDate)]; }
		set { base[nameof(BirthDate)] = value; }
	}

}

public class Program
{
	public static void Main()
	{
		var p = new Person();
		p.FirstName = "Bart";
		p.LastName = "Simpson";
		p.BirthDate = new DateTime(1981, 2, 23);

		using (var db = BaDatabase.Create("MyDatabase"))
		{
			db.Save(p);
			// When Save is called on a new record, the object is updated with the values from the 
			// database after inserting. So the object will have the identity field (and any other
			// defaults that are set on INSERT.

			var p2 = db.Get<Person>(new { Id = p.Id }).FirstOrDefault();
			Console.WriteLine($"[{p2.Id}] {p2.FirstName} {p2.LastName}, born {p2.BirthDate:D}.");
		}
	}
}
```