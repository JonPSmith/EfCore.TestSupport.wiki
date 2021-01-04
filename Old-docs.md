# Version 3.2.0 documentation links

This document has links to documentation for the EfCore.TestSupport, version 3.2.0.

* [Helpers to create a Sqlite in-memory database for unit testing](https://github.com/JonPSmith/EfCore.TestSupport/wiki/Version320---Sqlite-in-memory-test-database)
* [Helpers to create connection strings with a unique database name (via appsetting.json)](https://github.com/JonPSmith/EfCore.TestSupport/wiki/Using-appsettings.json-file-in-unit-tests)
* [Helpers for creating unique SQL Server databases for unit testing](https://github.com/JonPSmith/EfCore.TestSupport/wiki/Creating-connection-strings)
* [Helpers for creating unique SQL Server databases for unit testing](https://github.com/JonPSmith/EfCore.TestSupport/wiki/Version320---Helpers-for-creating-an-empty-database,-and-deleting-SQL-unit-test-databases)
* [Helpers to create Cosmos DB databases linked to Azure Cosmos DB Emulator](https://github.com/JonPSmith/EfCore.TestSupport/wiki/Create-Cosmos-DB-options)
* [Ways to make sure your database has an up-to-date schema and is empty](https://github.com/JonPSmith/EfCore.TestSupport/wiki/5.-Quickly-create-empty-database)
* [Various tools for getting test data, or file paths to test data](https://github.com/JonPSmith/EfCore.TestSupport/wiki/Test-Data-tools)
* [A tool for applying a SQL script file to a EF Core database](https://github.com/JonPSmith/EfCore.TestSupport/wiki/Run-SQL-Script)
* [Tools for capturing EF Core logging](https://github.com/JonPSmith/EfCore.TestSupport/wiki/Version320---Capture-EF-Core-logging)
* [EfSchemaCompare, a tool for people using SQL scripts to migrate their database](https://github.com/JonPSmith/EfCore.TestSupport/wiki/9.-EfSchemaCompare)
   * [How to use](https://github.com/JonPSmith/EfCore.TestSupport/wiki/How-to-use-the-EfSchemaCompare-feature)
   * [Configuration](https://github.com/JonPSmith/EfCore.TestSupport/wiki/EfSchemaCompare-config)
   * [Limitations](https://github.com/JonPSmith/EfCore.TestSupport/wiki/EfSchemaCompare-limitations)
* [Seed from Production](https://github.com/JonPSmith/EfCore.TestSupport/wiki/Seed-from-Production-feature)
   * [1a. Extract stage](https://github.com/JonPSmith/EfCore.TestSupport/wiki/Seed-from-Production---Extract-stage)
   * [1b. Anonymization](https://github.com/JonPSmith/EfCore.TestSupport/wiki/Seed-from-Production---Anonymization)
   * [2.  Seed stage](https://github.com/JonPSmith/EfCore.TestSupport/wiki/Seed-from-Production---Seed-database)
   * [Using with DDD](https://github.com/JonPSmith/EfCore.TestSupport/wiki/Seed-from-Production---Domain-Driven-Design)

* [xUnit Fluent Validations](https://github.com/JonPSmith/EfCore.TestSupport/wiki/xUnit-Fluent-Validations)

## Notes on running unit tests 

### Running in NET Core

In NET Core the EfCore.TestSupport features work when running the unit tests via Visual Studio Test Explorer, or any other test runner such as Resharper.

### Running in NET Framework

In NET Framework, by default, EfCore.TestSupport methods that accessing files or appsettings fails when running via Visual Studio Test Explorer (but resharper works). This is because the NET Framework XUnit runner defaults to using a shadow copy. The solution is to add a XUnit configuration file to turn off the shadow copy. I have added a project called `Net472Test` to test this and you can find my [XUnit xunit.runner.json file here ](https://github.com/JonPSmith/EfCore.TestSupport/blob/master/Net472Test/xunit.runner.json) that provides the correct setup. NOTE: read the [XUnit config docs](https://xunit.github.io/docs/configuring-with-json) as you need to set the file properties for it to work.
