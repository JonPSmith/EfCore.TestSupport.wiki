## 4. Helpers for creating unique SQL Server databases

The library has two methods that will create options to provide an SQL Server database for unit testing. 
One provides a class-level unique database name, and one provides a method-unique database name.  
*NOTE: you need at least unit test class-level unique databases when using xUnit, because xUnit runs all the unit test classes in parallel, and you don't want multiple unit tests trying to update the same database!*

### The `CreateUniqueClassOptions()` extension method

This returns a SQL Server options with the connection string from the `appsettings.json` file
but the name of the database now has the type name of the object (which should be `this`) 
as a suffix. See test code below

```c#
[Fact]
public void TestSqlServerUniqueClassOk()
{
    //SETUP
    //ATTEMPT
    var options = this.CreateUniqueClassOptions<EfCoreContext>();
    using (var context = new EfCoreContext(options))
    {
        //VERIFY
        var builder = new SqlConnectionStringBuilder(context.Database.GetDbConnection().ConnectionString);
        builder.InitialCatalog.ShouldEndWith(this.GetType().Name);
    }
}
```

It has one, optional bool parameter of `throwOnClientServerWarning` which defaults to true, which means EF Core will throw an exception if a `QueryClientEvaluationWarning` is logged. Setting it to false turns off the exception.

### The `CreateUniqueMethodOptions()` extension method

This returns a SQL Server options with the connection string from the `appsettings.json` file
but the name of the database now has the type name of the object (which should be `this`) 
followed by the method name as a suffix. See test code below

```c#
[Fact]
public void TestSqlServerUniqueMethodOk()
{
    //SETUP
    //ATTEMPT
    var options = this.CreateUniqueMethodOptions<EfCoreContext>();
    using (var context = new EfCoreContext(options))
    {

        //VERIFY
        var builder = new SqlConnectionStringBuilder(context.Database.GetDbConnection().ConnectionString);
        builder.InitialCatalog
            .ShouldEndWith($"{GetType().Name}.{nameof(TestSqlServerUniqueMethodOk)}" );
    }
}
```

*NOTE: You should really need the `CreateUniqueMethodOptions<T>` method, as
xUnit runs the methods inside a test class serially, so `CreateUniqueClassOptions<T>`
should be enough to avoid parallel unit tests accessing the same database.

### EF Core 3+ ONLY (not in EF Core 2.1)
All the previous extention methods have an optional parameter that allows you to set extra options at the `DbContextOptionsBuilder<T>` level. Below is part of the unit tests showing how to add/override options.

```c#
//... previous code removed to focus on the feature
var options2 = this.CreateUniqueMethodOptions<BookContext>(
    builder => builder.UseQueryTrackingBehavior(QueryTrackingBehavior.NoTracking)); //sets a tracking behviour
using (var context = new BookContext(options2))
{
    //VERIFY
    var book = context.Books.First();
    context.Entry(book).State.ShouldEqual(EntityState.Detached);
}
```

### EF Core 2.1 ONLY (not in EF Core 3+)
The methods has one, optional bool parameter of `throwOnClientServerWarning` which defaults to true, which means EF Core will throw an exception if a `QueryClientEvaluationWarning` is logged (NOT in EF Core 3+). Setting it to false turns off the exception.
