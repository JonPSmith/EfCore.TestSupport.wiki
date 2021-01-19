# Making sure your database has an up-to-date schema and empty

Once you have got a unique  name for your unit test database the next challenge is to:

- Make use the database's schema matches the `Model` database Model that EF Core creates by scanning your entity classes and any EF Core configuration code.
- Having a known database state to start with. An empty database achieves this.

## Using `EnsureDeleted`, then `EnsureCreated`

The standard way of creating an empty database with the latest schema to match EF Core's `Model` of the database is to run the following code.

```c#
context.Database.EnsureDeleted();
context.Database.EnsureCreated();
```

This is the default way to reset the schema and data of your unit test database.

*NOTE: For a SQL database this used to be very slow (~10 seconds on my PC), but with NET 5 Microsoft's `SqlClient` library was improved and its MUCH faster (~1.5 seconds on my PC). That makes a great improvement.*

## For SQL Server use TestSupport's `EnsureClean` method

When asking about unit tests on the [EF Core issue pages](https://github.com/dotnet/efcore/issues/19635#issuecomment-611006882) Arthur Vickers on the EF Core team talked about a `EnsureClean` method for SQL Server that wipes a database's schema + data and then, by default, calls the `EnsureCreated` method to recreate the database schema. This is about 50% faster than the `EnsureDeleted` / `EnsureCreated` method.

While acknowledging this came from the EF Core code I converted it to a method inside the EfCore.TestSupport library. Here is an example of using the `EnsureClean` method to reset the database schema and empty the data.

```c#
[Fact]
public void TestExampleSqlServerEnsureClean()
{
    //SETUP
    var options = this.
        CreateUniqueClassOptions<MyDbContext>();

    using var context = new MyDbContext(options);

    context.Database.EnsureClean();

    //… rest of test removed 
}
```

### The `EnsureClean`'s `setUpSchema` parameter

NOTE: The `EnsureClean` method has a parameter boolean parameter called `setUpSchema` that defaults to true. If you set this to false then it doesn't call the `EnsureClean` method, which allows you to use another way to set the database schema.*

**WARNING**: The `EnsureClean` method doesn't delete the default EF Core migration table, so if you want to call `EnsureClean(false)` followed by `context.Database.Migrate()`, then you must set a different migration table name - see [this example](https://github.com/JonPSmith/EfCoreinAction-SecondEdition/blob/Part2/Test/UnitTests/TestDataLayer/Ch09_MultipleDbsOnDatabase.cs) from the associated GitHub repo for my book, [Entity Framework Core in Action, second edition](https://bit.ly/EfCoreBookEd2).

## Deleting all the unit tests for one project

In a project you are likely to create a LOT of databases, and its a bit of a pain to delete them all. I have therefore created a static method called `DeleteAllUnitTestDatabases` which will delete all the databases starting with the `appsettings.json` file's `UnitTestConnection` connection string's database name (see [Creating connection strings](https://github.com/JonPSmith/EfCore.TestSupport/wiki/Creating-connection-strings)).

So, if your `UnitTestConnection` connection contains the 

```text
"Server=(localdb)\\mssqllocaldb;Database=EfCore.TestSupport-Test;...
```

Then when you call the `DeleteAllUnitTestDatabases` method it will wipe all the databases starting with `EfCore.TestSupport-Test`.

Here is a unit test, guarded by the attribute `[RunnableInDebugOnly]`, that you should run after a change to your `DbContext` or entity classes.

```c#
//Run this method to wipe ALL the test databases using your appsetting.json connection string
//You need to run it in debug mode - that stops the unit test being run when you "run all" unit tests
[RunnableInDebugOnly]
public void DeleteAllTestDatabasesOk() 
{
    var numDeleted = DatabaseTidyHelper 
        .DeleteAllUnitTestDatabases();
    _output.WriteLine( "This deleted {0} databases.", numDeleted);
}
```
