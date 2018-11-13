[Back to BizArk.Data API Reference](BizArk.Data-API-Reference)

Extension methods for working with objects in the System.Data.SqlClient namespace.

## Methods
* `public static IEnumerable<SqlParameter> AddParameters<T>(this SqlCommand cmd, string paramNameRoot, IEnumerable<T> values, SqlDbType? dbType = null, int? size = null)` - This will add an array of parameters to a SqlCommand. This is used for an IN statement. Use the returned value for the IN part of your SQL call. (i.e. SELECT * FROM table WHERE field IN ({paramNameRoot}))
* `public static string DebugText(this SqlCommand cmd)` - Converts the command into TSql that can be executed in Sql Server Management Studio.