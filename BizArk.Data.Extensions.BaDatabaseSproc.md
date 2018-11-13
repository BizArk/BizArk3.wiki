[Back to BizArk.Data API Reference](BizArk.Data-API-Reference)

Extension methods for `BaDatabase` to support calling stored procedures.

_NOTE: There are Async versions of these methods._

## Basic Database Methods
* `public static int ExecuteNonQuery(this BaDatabase db, string sprocName, object parameters = null)` - Executes a Transact-SQL statement against the connection and returns the number of rows affected.
* `public static object ExecuteScalar(this BaDatabase db, string sprocName, object parameters = null, object dflt = null)` - Executes the query, and returns the first column of the first row in the result set returned by the query. Additional columns or rows are ignored.
* `public static T ExecuteScalar<T>(this BaDatabase db, string sprocName, object parameters = null, T dflt = default(T))` - Executes the query, and returns the first column of the first row in the result set returned by the query. Additional columns or rows are ignored.
* `public static void ExecuteReader(this BaDatabase db, string sprocName, Func<DbDataReader, bool> processRow)` - Sends the System.Data.SqlClient.DbCommand.CommandText to the System.Data.SqlClient.DbCommand.Connection and builds a System.Data.SqlClient.DbDataReader. The reader is only valid during execution of the method. Use processRow to process each row in the reader.
* `public static void ExecuteReader(this BaDatabase db, string sprocName, object parameters, Func<DbDataReader, bool> processRow)` - Sends the System.Data.SqlClient.DbCommand.CommandText to the System.Data.SqlClient.DbCommand.Connection and builds a System.Data.SqlClient.DbDataReader. The reader is only valid during execution of the method. Use processRow to process each row in the reader.

## Typed Object Methods
* `public static T GetObject<T>(this BaDatabase db, string sprocName, object parameters = null, Func<IDataReader, T> load = null)` - Instantiates the object and sets properties based on the field name. Only returns the first row.
* `public static IEnumerable<T> GetObjects<T>(this BaDatabase db, string sprocName, object parameters = null, Func<DbDataReader, T> load = null)` - Instantiates the object and sets properties based on the field name. Only returns the first row.

## Dynamic Methods
* `public static dynamic GetDynamic(this BaDatabase db, string sprocName, object parameters = null)` - Gets the first row as a dynamic object.
* `public static IEnumerable<dynamic> GetDynamics(this BaDatabase db, string sprocName, object parameters = null)` - Returns the results of the SQL command as a list of dynamic objects.
