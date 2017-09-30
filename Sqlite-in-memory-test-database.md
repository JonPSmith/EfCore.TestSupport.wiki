## 1. Helpers to create an in-memory Sqlite database

The `sqliteInMemory.CreateOptions<T>` method will create options that will
provide a sqlite, in-memory database for unit testing. The code below shows 
how is can be used.

```c#
[Fact]
public void TestSqliteOk()
{
    //SETUP
    var options = SqliteInMemory.CreateOptions<EfCoreContext>(); 
    using (var context = new EfCoreContext(options))
    {
        //... rest of unit test goes here
```

It has one, optional bool parameter of `throwOnClientServerWarning` which defaults to false.
If set to true it will configure EF Core to throw an expection if a `QueryClientEvaluationWarning` is logged.