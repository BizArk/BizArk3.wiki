The BizArk.Data project provides a way to interact with data in a non-ORM way. ORM (Object Relational Mapping) tools are great until they aren't, then you find that you are doing a lot of work and causing difficult to debug errors just to avoid typing some simple SQL statements. BizArk Data helps fill the gap.

## Start with `BaDatabase`
[`BaDatabase`](BizArk.Data.BaDatabase) is the core class of the BizArk Data project. It encapsulates the database connection and manages it's lifetime. If certain errors are detected, such as deadlock, the connection can be recreated and the command or transaction can be automatically tried again. 

The class is agnostic to database vendors, as long as the vendor provides classes that inherit from DbConnection, DbCommand, and DbTransaction. There is a Microsoft Sql Server implementation of the `BaDatabase` class named [`SqlServerDatabase`](BizArk.Data.SqlServer.SqlServerDatabase). Supporting a new vendor only takes a few lines of code, so don't shy away just because BizArk Data doesn't support your vendor.

### Register `BaDatabase` factories
One way to create a new database instance is to use the factory register. `BaDatabase` provides a method to register a named factory method (which can be a lambda). You would register factory methods during the application startup. When you need a new instance, you pass the same name into the `Create()` method and a new instance is created for you.

### Extracting Data from the Database
BizArk Data provides a number of ways to extract data from the database. The method `BaDatabase.ExecuteReader()` forms the basis of all the other extension methods for extracting data. It takes a `DbCommand` and a function that is called for every row in the DbDataReader, at least until it returns false, then it stops reading.

The function can be a lambda or any other method that takes a single DbDataReader as an argument. This function is only responsible for reading the data from the row it is currently on. You should not call any methods on the `DbDataReader` that might increment the row.

```c#
using (var db = BaDatabase.Create("MyDatabase"))
{
	var cmd = new SqlCommand("SELECT * FROM Person");
	var people = new List<Person>();
	db.ExecuteReader(cmd, (rdr) =>
	{
		var p = new Person()
		{
			Id = rdr.GetInt32(0),
			FirstName = rdr.GetString(1),
			LastName = rdr.GetString(2),
			BirthDate = rdr.GetDateTime(3)
		};
		people.Add(p);

		return true;
	});
}
```

### Extracting Data Using Extraction Extension Methods
This example shows reading data from the `DbDataReader`, but you can see there are some complexities that you might not want to deal with. BizArk Data provides extension methods to help with this.

The most basic is `BizArk.Core.Extensions.DataExt.DataExt`. This class is actually in `BizArk.Core`, but is available if you are using `BizArk.Data`. It provides simple typed methods for getting data from an `IDataReader` using the field name (ex: `LastName = rdr.GetString("LastName")`). 

The easiest way to get data out of the database if you are using strongly-typed objects is to use the extension methods available in `BizArk.Data.ExtractExt`. The `GetObject<T>()` and `GetObjects<T>()` methods will automatically populate properties of the model that match with fields in the `DbDataReader`. If the fields don't match, you can pass in a lambda method to manually set the fields.

```c#
using (var db = BaDatabase.Create("MyDatabase"))
{
	var cmd = new SqlCommand("SELECT * FROM Person");
	var people = db.GetObjects<Person>(cmd);
}
```

If you don't need strongly-typed objects, it's even easier. I've found that working with dynamics when you are simply reading data out of the database and pushing them into your UI is much simpler. Save the strongly-typed classes for areas where there is significant business logic. This leaves you with far less code to maintain and there are opportunities to do minor patches without having to recompile. For example, if you are using ASP.Net MVC and have a Razor view page where you need to quickly expose a new field from the database, you just need to add the field to the stored procedure (we frequently use stored procedures for this reason) then add it to the `cshtml` page and push those update out. Obviously a full build is recommended, but this ability has saved my team from having to do an expensive full build/release cycle on a few occassions, and has made the business folks happy that we could accommodate their request so quickly (or customer service if it was a bug fix).

```c#
using (var db = BaDatabase.Create("MyDatabase"))
{
	var cmd = new SqlCommand("SELECT * FROM Person");
	var people = db.GetDynamics(cmd);
}
```

### Using Stored Procedures
Many organizations use stored procedures to access and udpate data. The [`BaDatabaseSproc`](BizArk.Data.Extensions.BaDatabaseSproc) class provides extension methods for working with stored procedures. It includes methods for extraction, as well as basic CRUD methods.

```c#
using (var db = BaDatabase.Create("MyDatabase"))
{
	var bart = db.GetDynamic("MyPeopleSproc", new { Id = 1003 });
}
```

### Using Transactions
Transactions are a great way to ensure that all database updates happen or none of them do. `BaDatabase` provides some methods to make working with transactions a little easier.

`BaDatabase.BeginTransaction()` starts a transaction off of the current connection. The transaction is stored in `BaDatabase` and used for every command that is executed against it. The method returns a `BaTransaction` object that you can put into a using statement to automatically handle rolling back the transaction if `Commit()` is not called.

```c#
using (var db = BaDatabase.Create("MyDatabase"))
using (var trans = db.BeginTransaction())
{
	// Some complex database updates
	trans.Commit();
}
```

As great as `BeginTransaction()` is, it doesn't deadlock detection and retry. For deadlock detection and retry, use `TryTransaction()` instead. This method will automatically create the transaction and commit it for you. If there is an exception, it will roll the transaction back then rethrow the exception. If a deadlock is detected, the database connection is reset and the transaction will be retried up to the number of times specified in `BaDatabase.RetriesOnDeadlock` property (defaults from the `BaDatabase.DefaultRetriesOnDeadlock` static property).

```c#
using (var db = BaDatabase.Create("MyDatabase"))
{
	db.TryTransaction(() =>
	{
		// Some complex database updates
	});
}
```

### `BaDatabase` Recommended Practices
Since this class encapsulates a connection, it should be used with similar caution as the `DbConnection` object it encapsulates. 

- Call `Dispose()` when you are done with the connection otherwise you might find yourself out of database connections.
- Call `Dispose()` quickly. Do not try to keep a database instance around for too long, since it is tying up a possibly expensive connection to your database.
- Use `BaDatabase.TryTransaction()` instead of `BaDatabase.BeginTransaction()`. `TryTransaction()` provides some additional features, such as deadlock detection with automatic retry. Also, you don't need to worry about calling `Commit()` or `Rollback()`, they are handled for you.
- Only use a `BaDatabase` instance on the thread that created it. Use caution when using the async versions of the methods since simultaneous calls to the database might cause exceptions.

## Use a Repository Layer
The repository pattern allows you to extract database logic from your code. I have found that keeping this layer as dumb as possible works best. By this, I mean there should be no business logic in your repository. Any conditional logic in the repository would be considered a [code smell](https://en.wikipedia.org/wiki/Code_smell). By doing this, you don't confuse the code that need to handle validation or other types of business logic with setting SQL commands.

BizArk data supports the repository pattern by having `BaDatabase` implement [`IBaRepository`](BizArk.Data.IBaRepository). This interface has no methods or properties, it is intended solely to provide an interface to hang extension methods off of. When you implement this pattern, you would store the `BaDatabase` as an `IBaRepository` and implement a static class with extension methods that call into your database.

```c#
using BizArk.Data.Examples.MyRepository;
using BizArk.Data.Sproc;

namespace BizArk.Data.Examples
{
	public class RepositoryDriver
	{

		public void ExtensionRepository()
		{
			using (var db = BaDatabase.Create("MyDatabase"))
			{
				IBaRepository rep = db;
				rep.GetPerson(1002);
			}
		}

	}

	namespace MyRepository
	{

		public static class MyRepository
		{
			public static Person GetPerson(this IBaRepository rep, int Id)
			{
				return rep.DB.GetObject<Person>("GetPersonSproc", new { Id });
			}
		}

	}
}
```

By implementing this as extension methods, you don't fall into the trap of storing state in the repository (state is a code smell) and you can easily import multiple repositories to get the methods you need.

If you prefer, you can also implement this pattern using custom classes. If you do this, it is recommended that you, at least, implement the `ISupportBaDatabase` interface. This interface can be passed around so that it is easy to get to the `BaDatabase` instance. This is useful for sharing the instance. For this reason, you will probably want to include a constructor for your custom repository classes that takes an `ISupportBaDatabase` parameter.

I typically keep my business logic in either an ASP.Net MVC controller or in a "manager" class which can act as a facade to more complex business rules if I need to share it amongst multiple locations in code. Either way, keeping the SQL out of your business logic and business logic out of your SQL will help keep the code in both layers maintainable.

## BizArk Table Objects
There are parts of BizArk Data that are ORM-like. [`BaTableObject`](BizArk.Data.BaTableObject) can serve many of the same functions as an ORM, but is designed to be scalable and easy to work with.

- Can be loaded from any arbitrary SQL, including stored procedures, or whatever else returns data from your database.
- Doesn't impose restrictions on your data. Can adapt to changes without recompiling (though a restart might be needed if the changes to the schema are needed).
- Does not try to update your database schema.
- There is no need to load the object from the database just to update a couple fields and save it.
- An object can be partially loaded. You don't need to get every field out of the database, nor do you need to create custom models just for slightly different functionality. Trying to get a field that isn't loaded can be set to throw an exception so you know when you have broken the contract.
- The extension class [`SqlServerBaTableExt`](BizArk.Data.SqlServer.Extensions.SqlServerBaTableExt) has methods available to allow you to fetch, save, and remove records from the database using `BaTableObject`.
- You can create strongly-typed objects so you know what fields are available, or you can just use the base class as a dictionary.
- Validation logic can be retrieved from the database schema for the table (such as data type, length, allows NULL, etc).

### Example of Partial Object Save Without Load
```c#
using (var db = BaDatabase.Create("MyDatabase"))
{
	var p = new Person();
	p.Id = 1002;
	p.BirthDate = new DateTime(1982, 02, 23);
	db.Save(p);
}
```

## Recommended Practices
These are practices that I've found useful when working with BizArk Data.

- Store the `BaDatabase` instance as an `IBaRepository` and create extension methods that extend `IBaRepository`.
- Do not implement any business logic in your repository layer. The repository layer should simply prepare SQL statements and process their result so calling code doesn't need to deal with anything database specific.
- Use dynamics when simply passing data to the UI or out of an API. Using strongly-typed objects when dealing with complex business logic.