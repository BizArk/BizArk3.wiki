[Back to BizArk.Data API Reference](BizArk.Data-API-Reference)

Abstract base class for working with databases. Encapsulates the `DbConnection` object and manages the lifetime of it, including closing it and recreating it as necessary. Provides some basic methods for accessing the database that are similar to what is found directly on DbCommand, such as ExecuteNonQuery, ExecuteScalar, and ExecuteReader. There are async versions of these methods as well.

NOTE: This is an abstract base class. To connect to a database, either use [`SqlServerDatabase`](BizArk.Data.SqlServer.SqlServerDatabase) or create a vendor specific class that derives from this class. Vendor specific classes are easy to create, just a couple of simple methods, so don't let that scare you away.

## Interfaces
* [`IBaRepository`](BizArk.Data.IBaRepository)
* `IDisposable`

## Abstract Methods
* `protected abstract DbConnection InstantiateConnection` - Instantiate the Connection object. The connection should not be opened.
* `protected abstract DataTable GetSchema(DbConnection conn, string tableName)` - Gets a DataTable with no rows that represents the table. Recommended: `SELECT * FROM {tableName} WHERE 0 = 1`.

## Properties
* `public DbConnection Connection { get; }` - Gets the connection to use for this database. If not set, calls `InstantiateConnection` and opens it. For async, use `GetConnectionAsync` instead.
* `public BaTransaction Transaction { get; }` - Gets the currently executing transaction for this database instance.

## Methods
* `protected virtual void ExecuteCommand(DbCommand cmd, Action<DbCommand> execute)` - All database calls should go through this method. It ensures the connection is properly established and the command is setup correctly. Also handles deadlock detection for non-transactional commands.
* `protected async virtual Task ExecuteCommandAsync` - Asynchronous version of `ExecuteCommand`.
* `public int ExecuteNonQuery(DbCommand cmd)` - Executes the command and returns the number of rows that were changed.
* `public async Task<int> ExecuteNonQueryAsync(DbCommand cmd)` - Asynchronous version of `ExecuteNonQuery`.
* `public object ExecuteScalar(DbCommand cmd, object dflt = null)` - Executes the command, and returns the first column of the first row in the result set. Additional columns or rows are ignored.
* `public async Task<object> ExecuteScalarAsync(DbCommand cmd, object dflt = null)` - Asynchronous version of `ExecuteScalar`.
* `public T ExecuteScalar<T>(DbCommand cmd, T dflt = default(T))` - Typed version of `ExecuteScalar`. Uses ConvertEx to ensure the value is of the correct data type.
* `public async Task<T> ExecuteScalarAsync<T>(DbCommand cmd, T dflt = default(T))` - Asynchronous version of `ExecuteScalar<T>`.
* `public void ExecuteReader(DbCommand cmd, Func<DbDataReader, bool> processRow)` - Executes the command and processes the returned DbDataReader. The reader is only valid during execution of the method. Use processRow to process each row in the reader.
* `public async Task ExecuteReaderAsync(DbCommand cmd, Func<DbDataReader, Task<bool>> processRow)` - Asynchronous version of `ExecuteReader`.
* `public void ResetConnection()` - Disposes of the connection and allows it to be recreated.

## Transaction Methods
* `public BaTransaction BeginTransaction()` - Starts a transaction. Must call Dispose on the transaction.
* `public async Task<BaTransaction> BeginTransactionAsync()` - Asynchronous version of `BeginTransaction`.
* `public void TryTransaction(Action batch)` - Creates a transaction and executes the batch within it. If a deadlock is detected, rolls the transaction back and tries again (calling the `batch` method).
* `public async void TryTransactionAsync(Func<Task> batch)` - Asynchronous version of `TryTransaction`.
* `public T TryTransaction<T>(Func<T> txn)` - Creates a transaction and executes the batch within it. If a deadlock is detected, rolls the transaction back and tries again. Returns the value returned from the batch.
* `public async Task<T> TryTransactionAsync<T>(Func<Task<T>> txn)` - Asynchronous version of `TryTransaction<T>`.

## Utility Methods
* `protected virtual void PrepareCommand(DbCommand cmd)` - Called from `ExecuteCommand` before executing it. Override in order to do something with the command before it is executed. _NOTE: Base method does nothing._
* `public DataTable GetSchema(string tableName)` - Gets the schema for a table from the database.
* `public async Task<DataTable> GetSchemaAsync(string tableName)` - Asynchronous version of ``.
* `public async Task<DbConnection> GetConnectionAsync()` - Gets the connection instance. If there isn't one, instantiates it and opens it asynchronously. Simply use the `Connection` property for non-async version.

## Static Properties
* `public static short DefaultRetriesOnDeadlock { get; set; }` - Gets or sets the default number of times to retry a command if a deadlock is identified. Defaults to 1.
* `public static IEnumerable<KeyValuePair<string, Func<BaDatabase>>> DbFactories { get; }` - Gets the registered factories.

## Static Methods
* `public static void Register(string name, Func<BaDatabase> create)` - Register a factory method to instantiate the appropriate BaDatabase.
* `public static void Unregister(string name)` - Unregisters a factory method.
* `public static BaDatabase Create(string name)` - Creates the BaDatabase from the connection string named in the config file.