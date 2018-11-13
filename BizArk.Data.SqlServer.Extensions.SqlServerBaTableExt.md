[Back to BizArk.Data API Reference](BizArk.Data-API-Reference)

Extension methods for `IBaRepository` to work with `BaTableObject`.

_NOTE: There are Async versions of these methods._

## Methods
* `public static void Save<T>(this IBaRepository rep, T obj, params string[] restricted)` - Saves the table object (INSERT and UPDATE). Does not handle validation.
* `public static void Delete<T>(this IBaRepository rep, T obj)` - Deletes the table object from the database.
* `public static IEnumerable<T> Get<T>(this IBaRepository rep, object key, params string[] flds)` - Gets the requested object out of the database.
