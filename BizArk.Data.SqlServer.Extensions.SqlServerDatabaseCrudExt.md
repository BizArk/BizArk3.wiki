[Back to BizArk.Data API Reference](BizArk.Data-API-Reference)

Extension methods for `BaDatabase` to support `INSERT`/`UPDATE`/`DELETE` in Sql Server.

_NOTE: There are Async versions of these methods._

## Methods
* `public static dynamic Insert(this BaDatabase db, string tableName, object values)` - Inserts a new record into the table.
* `public static int Update(this BaDatabase db, string tableName, object key, object values)` - Updates the table with the given values.
* `public static int Delete(this BaDatabase db, string tableName, object key)` - Deletes the records with the given key.

