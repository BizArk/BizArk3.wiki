[Back to BizArk.Data API Reference](BizArk.Data-API-Reference)

Factory class for building `SqlServerDatabase` objects. Intended for use with `BaDatabase.Register()`.

## Properties
* `public string ConnectionString { get; }` - Gets the connection string for the database to create.

## Methods
* `public BaDatabase Create()` - Creates a new instance of SqlServerDatabase.

## Example
```c#
using BizArk.Data;
using BizArk.Data.SqlServer;

namespace Examples
{
	class Program
	{
		static void Main(string[] args)
		{
			var myFactory = new SqlServerDbFactory("MyConnectionString");
			BaDatabase.Register("MyDatabase", myFactory.Create);

			using (var db = BaDatabase.Create("MyDatabase"))
			{
				// Database logic...
			}
		}
	}

}
```
