The code below shows the extraction of data from production database, without any anonymisation (see [this link](https://github.com/JonPSmith/EfCore.TestSupport/wiki/Seed-from-Production---Anonymization) for anonymisation version).

```csharp
[RunnableInDebugOnly(DisplayName = "Needs database XYZ")]
public void ExampleExtract()
{
    var sqlSetup = new SqlServerProductionSetup<BookContext>
        ("ExampleDatabaseConnectionName");
    using (var context = new BookContext(sqlSetup.Options))
    {
        //1a. Read in the data to want to seed the database with
        var entities = context.Books
            .Include(x => x.Reviews)
            .Include(x => x.Promotion)
            .Include(x => x.AuthorsLink)
                .ThenInclude(x => x.Author)
            .ToList();

        //1b. Reset primary and foreign keys
        var resetter = new DataResetter(context);
        resetter.ResetKeysEntityAndRelationships(entities);

        //1c. Convert to JSON string
        var jsonString = entities.DefaultSerializeToJson();
        //1d. Save to JSON local file in TestData directory
        sqlSetup.DatabaseName.WriteJsonToJsonFile(jsonString);
    }
}
```

The things to note are:
* Line 1: I use the RunnableInDebugOnly attribute to stop the unit test being run in a normal run of the unit tests. This method only needs to be run if the database scheme or data changes.
* Line 4: the SqlServerProductionSetup class takes the name of a connection in the appsetting.json file and sets up the options for the given DbContext so that you can open it.
* Lines starting `var entities...`: Here I read in all the books with all their relationships that I want to save. 
* Line starting ` resetter.Reset...`: In this case the Resetter resets the primary keys and foreign keys to their default value. You need to do this to ensure EF Core works out the relationships via the navigational properties and creates new rows for all the data.
* Line starting `var jsonString...`: This uses a default setting for Json.NET’s SerializeObject method. This works in most cases, but you can write your own if you need different settings.
* Line starting `sqlSetup.DatabaseName...`: Finally, it writes the data in to a file in the TestData folder of your unit tests. You can supply any unique string which is used as part of the file name – typically I use the name of the database it came from, which the SqlServerProductionSetup class provides.
