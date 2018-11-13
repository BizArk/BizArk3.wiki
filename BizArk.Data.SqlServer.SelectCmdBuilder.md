[Back to BizArk.Data API Reference](BizArk.Data-API-Reference)

Builds a complex SELECT SqlCommand object. Supports paging, COUNT, TOP, and DISTINCT.

_NOTE: Table and field names can contain aliases. This class does not provide any logic to prevent invalid names or aliases. It is simply a way to create a complex SELECT statement that can be easily controlled with business logic without having to resort to messy string concatenation._

## Constructors
* `public SelectCmdBuilder(string baseTable)` - Creates an instance of SelectCmdBuilder with the primary table name.

## Properties
* `public string BaseTable { get; }` - Gets the base table for the select command.
* `public bool Distinct { get; set; }` - Gets or sets a flag that determines if the DISTINCT keyword should be included in the SQL.
* `public int? Top { get; set; }` - Gets or sets the number of records to return. Set to null to get all the records.
* `public string RowNbrFldName { get; set; }` - Gets or sets the name of the row number field when using the paged CreateCmd. This must have a value or the query won't work. Defaults to "RowNbr".
* `public string CountFldName { get; set; };` - Gets or sets the name of the count field when using the paged CreateCmd. Set this to null to omit the count from the query. Defaults to "TotalRows".
* `public List<string> Fields { get; }` - Gets the list of fields that you can add to. Fields are not validated, they are simply added to the list of fields in the SQL.
* `public List<string> Joins { get; }` - Gets the list of joins that you can add to. Should be in the form of `JOIN MyTable mt ON (mt.SomeID = xx.SomeID)`. Joins are not validated, they are simply added to the list of joins in the SQL.
* `public List<string> Criteria { get; }` - Gets the list of criteria that you can add to. Criteria is always put joined using AND. Criteria is not validated, it is simply added to the criteria in the SQL.
* `public List<string> OrderBy { get; }` - Gets the list of order by fields that you can add to. Should be in the form of `MyField ASC` or `xx.MyField DESC`.
* `public SqlParameterList Parameters { get; }` - Gets the list of parameters that you can add to.

## Methods
* `public SqlCommand Build()` - Creates the command that will return all of the results.
* `public SqlCommand Build(int skip, int take)` - Creates a command that will return a single page of results.
* `public SqlCommand BuildCounter()` - Creates a command that will tell you how many results there are for this SQL.

## Example
```c#
using BizArk.Data;
using BizArk.Data.ExtractExt;
using BizArk.Data.SqlServer;
using System;

namespace Examples
{
	class Program
	{
		static void Main(string[] args)
		{
			var myFactory = new SqlServerDbFactory("MyConnectionString");
			BaDatabase.Register("MyDatabase", myFactory.Create);

			var includeEmail = true;
			var searchTerm = "john";

			using (var db = BaDatabase.Create("MyDatabase"))
			{
				var cmdBldr = new SelectCmdBuilder("Person p");
				cmdBldr.Fields.AddRange(new[] { "p.Id", "p.FirstName", "p.LastName" });
				cmdBldr.Criteria.Add("p.FirstName LIKE '%@name%'");
				cmdBldr.Parameters.AddValues(new { name = searchTerm });

				if (includeEmail)
				{
					cmdBldr.Fields.AddRange(new[] { "ea.Id AS EmailID", "ea.EmailAddress" });
					cmdBldr.Joins.Add("LEFT JOIN EmailAddress ea ON (p.EmailID = ea.Id)");
				}

				var cmd = cmdBldr.Build();
				var people = db.GetDynamics(cmd);
			}
		}
	}

}
```