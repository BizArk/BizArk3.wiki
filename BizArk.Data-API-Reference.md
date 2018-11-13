BizArk.Data contains classes to provide a simple and consistent way to access databases, instead of using an ORM. It provides support for recovering from some types of errors, such as deadlocks.

[![NuGet](https://img.shields.io/nuget/vpre/BizArk.Data.svg)](https://www.nuget.org/packages/BizArk.Data)

## BizArk.Data
* **[`BaDatabase`](BizArk.Data.BaDatabase)** - Abstract base class for working with databases. Encapsulates the `DbConnection` object and manages the lifetime of it, including closing it and recreating it as necessary. Provides some basic methods for accessing the database that are similar to what is found directly on DbCommand, such as ExecuteNonQuery, ExecuteScalar, and ExecuteReader. There are async versions of these methods as well.
* **[`BaTableObject`](BizArk.Data.BaTableObject)** - Derived from [`BaObject`](BizArk.Core.Data.BaObject). Provides a container for working with database tables in an ORM-like fashion.
* **[`BaTransaction`](BizArk.Data.BaTransaction)** - A wrapper around DbTransaction to make working with transactions simpler. Can only be created by calling `BaDatabase.BeginTransaction`.
* **[`ISupportBaDatabase`](BizArk.Data.ISupportBaDatabase)** - Provides a way to get a database instance from the object. Useful for passing a single BaDatabase instance around.
* **[`IBaRepository`](BizArk.Data.IBaRepository)** - Provides a convenient mechanism to hook extension methods up to the BaDatabase class or any class that implements this interface. This encourages the use of stateless repository methods, which is considered a best practice.

## BizArk.Data.Extensions
_NOTE: Each extension is in its own namespace. This allows each one to be added individually._
* **[`DataExt`](BizArk.Data.Extensions.DataExt)** - Extension methods for `DbCommand`. 
<br> `using BizArk.Data.DataExt;`
* **[`BaDatabaseExtractExt`](BizArk.Data.Extensions.BaDatabaseExtractExt)** - Extension methods for `BaDatabase` to pull data out in either strongly-typed or dynamic objects. 
<br> `using BizArk.Data.ExtractExt;`
* **[`BaDatabaseSproc`](BizArk.Data.Extensions.BaDatabaseSproc)** - Extension methods for `BaDatabase` to support calling stored procedures. 
<br> `using BizArk.Data.Sproc;`

## BizArk.Data.SqlServer
* **[`SelectCmdBuilder`](BizArk.Data.SqlServer.SelectCmdBuilder)** - Builds a complex SELECT SqlCommand object.
* **[`SqlParameterList`](BizArk.Data.SqlServer.SqlParameterList)** - Used in `SelectCmdBuilder` to hold parameters while building the command.
* **[`SqlServerDatabase`](BizArk.Data.SqlServer.SqlServerDatabase)** - Derived from `BaDatabase` to support Microsoft Sql Server.
* **[`SqlServerDbFactory`](BizArk.Data.SqlServer.SqlServerDbFactory)** - Factory class for building `SqlServerDatabase` objects. Intended for use with `BaDatabase.Register()`.

## BizArk.Data.SqlServer.Extensions
_NOTE: Each extension is in its own namespace. This allows each one to be added individually._
* **[`SqlClientExt`](BizArk.Data.SqlServer.Extensions.SqlClientExt)** - Extension methods for working with objects in the System.Data.SqlClient namespace.
<br> `using BizArk.Data.SqlServer.SqlClientExt;`
* **[`SqlServerBaTableExt`](BizArk.Data.SqlServer.Extensions.SqlServerBaTableExt)** - Extension methods for `IBaRepository` to work with `BaTableObject`.
<br> `using BizArk.Data.SqlServer.BaTableExt;`
* **[`SqlServerDatabaseCrudExt`](BizArk.Data.SqlServer.Extensions.SqlServerDatabaseCrudExt)** - Extension methods for `BaDatabase` to support `INSERT`/`UPDATE`/`DELETE` in Sql Server.
<br> `using BizArk.Data.SqlServer.CrudExt;`