[Back to BizArk.Data API Reference](BizArk.Data-API-Reference)

A wrapper around `DbTransaction` to make working with transactions simpler. 

_NOTE: Can only be created by calling `BaDatabase.BeginTransaction()`._

_NOTE2: It is recommended that you use `BaDatabase.TryTransaction()` instead of managing the transaction yourself. TryTransaction automatically creates the transaction and commits or rolls it back as appropriate. It handles deadlocks within transactions as well._

## Interfaces
* `IDisposable`

## Properties
* `public BaDatabase Database { get; }` - Gets the database this transaction belongs to.
* `public DbTransaction Transaction { get; }` - Gets the transaction that this object wraps.

## Methods
* `public void Commit()` - Commits the transaction and invalidates this object.
* `public void Rollback()` - Rolls the transaction back and invalidates this object. This is automatically called in Dispose if Commit is not called.

## Example
```c#
static void Main(string[] args)
{
	var myFactory = new SqlServerDbFactory("MyConnectionString");
	BaDatabase.Register("MyDatabase", myFactory.Create);

	using (var db = BaDatabase.Create("MyDatabase"))
	{
		// Basic method of working with transactions (not recommended).
		using (var trans = db.BeginTransaction())
		{
			// Do some work in the database.
			trans.Commit();
		}

		// Preferred method of working with transactions.
		var value = db.TryTransaction(() =>
		{
			// Do some work in the database.
			return true; // Return whatever you want (perhaps a new ID?)
		});
	}
}
```