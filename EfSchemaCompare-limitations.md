There are a few limitations on what the EfSchemaCompare feature can check.
### Checks that the system can't do
1. Because I use EF Core's scaffolder I cannot check if an index is applied to a foreign key (the scaffolder assumes EF Core will do that by default). EF Core adds indexes to foreign keys.
### Checks that my software doesn't currently do
1. I have not included code to find/check  [alternate keys](https://docs.microsoft.com/en-us/ef/core/modeling/alternate-keys). I have added an issue (#1) to track this.
2. I have not included code to find/check [sequences](https://docs.microsoft.com/en-us/ef/core/modeling/relational/sequences).
### DbQuery cannot be checked
I cannot (currently) check DbQuery types. I output one warning with all the DbQuery types in so that you know that haven't been checked. You need to [`ignoreTheseErrors`](https://github.com/JonPSmith/EfCore.TestSupport/wiki/9a.----EfSchemaCompare-config#3-the-ignoretheseerrors-method) to ignore the error.