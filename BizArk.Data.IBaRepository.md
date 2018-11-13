[Back to BizArk.Data API Reference](BizArk.Data-API-Reference)

Provides a convenient mechanism to hook extension methods up to the BaDatabase class or any class that implements this interface. This encourages the use of stateless repository methods, which is considered best practice.

This interface is derived from [`ISupportBaDatabase`](BizArk.Data.ISupportBaDatabase).

This interface does not define any properties or methods of its own. It is intended as a way to hook extension methods onto the BaDatabase object.

## Example
```c#
using BizArk.Data;
using BizArk.Data.SqlServer;
using Examples.PersonRepositoryExt;
using System.Data.SqlClient;

namespace Examples
{
	class Program
	{
		static void Main(string[] args)
		{
			var myFactory = new SqlServerDbFactory("MyConnectionString");
			BaDatabase.Register("MyDatabase", myFactory.Create);

			using (var db = BaDatabase.Create("MyDatabase"))
			{
				var rep = (IBaRepository)db;
				var name = rep.GetPersonsName(1);
			}
		}
	}

}

// Wrap the repository class in a unique namespace to prevent all extension methods showing up.
namespace Examples.PersonRepositoryExt
{
	public static class PersonRepositoryExt
	{

		public static string GetPersonsName(this IBaRepository rep, int id)
		{
			var cmd = new SqlCommand("SELECT FirstName FROM Person WHERE Id = @id");
			cmd.Parameters.AddWithValue("id", id);
			return rep.DB.ExecuteScalar<string>(cmd);
		}

	}
}
```