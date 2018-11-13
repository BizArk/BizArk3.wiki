[Back to BizArk.Data API Reference](BizArk.Data-API-Reference)

Extension methods for `IBaRepository` to work with `BaTableObject`.

## Methods
* `public static void Save<T>(this IBaRepository rep, T obj, params string[] restricted)` - Saves the table object (INSERT and UPDATE). Does not handle validation.
* `public static async Task SaveAsync<T>(this IBaRepository rep, T obj, params string[] restricted)` - Asynchronous version of `Save`.
* `public static void Delete<T>(this IBaRepository rep, T obj)` - Deletes the table object from the database.
* `public static async Task DeleteAsync<T>(this IBaRepository rep, T obj)` - Asynchronous version of `Delete`.
* `public static IEnumerable<T> Get<T>(this IBaRepository rep, object key, params string[] flds)` - Gets the requested object out of the database.
* `public static async Task<IEnumerable<T>> GetAsync<T>(this IBaRepository rep, object key, params string[] flds)` - Asynchronous version of `Get`.