[Back to BizArk.Data API Reference](BizArk.Data-API-Reference)

Extension methods for `BaDatabase` to pull data out in either strongly-typed or dynamic objects.

## Methods
* `public static T GetObject<T>(this BaDatabase db, DbCommand cmd, Func<IDataReader, T> load = null)` - Instantiates the object and sets properties based on the field name. Only returns the first row.
* `public async static Task<T> GetObjectAsync<T>(this BaDatabase db, DbCommand cmd, Func<IDataReader, Task<T>> load = null)` - Asynchronous version of `GetObject`.
* `public static IEnumerable<T> GetObjects<T>(this BaDatabase db, DbCommand cmd, Func<DbDataReader, T> load = null)` - Instantiates the object and sets properties based on the field name. Only returns the first row.
* `public async static Task<IEnumerable<T>> GetObjectsAsync<T>(this BaDatabase db, DbCommand cmd, Func<DbDataReader, Task<T>> load = null)` - Asynchronous version of `GetObjects`.
* `public static dynamic GetDynamic(this BaDatabase db, DbCommand cmd)` - Gets the first row as a dynamic object.
* `public async static Task<dynamic> GetDynamicAsync(this BaDatabase db, DbCommand cmd)` - Asynchronous version of `GetDynamic`.
* `public static IEnumerable<dynamic> GetDynamics(this BaDatabase db, DbCommand cmd)` - Returns the results of the SQL command as a list of dynamic objects.
* `public async static Task<IEnumerable<dynamic>> GetDynamicsAsync(this BaDatabase db, DbCommand cmd)` - Asynchronous version of `GetDynamics`.
