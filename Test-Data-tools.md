### 6. Various tools for getting test data, or file paths to test data

The static class [TestData](https://github.com/JonPSmith/EfCore.TestSupport/blob/master/TestSupport/Helpers/TestData.cs)
contains a number of methods to help with loading or deleting test data. The methods use a directory called `TestData` in the project you call the method from.

I'm not going to describe the method and its parameters etc. as its fairly obvious and you can 
[look at the code](https://github.com/JonPSmith/EfCore.TestSupport/blob/master/TestSupport/Helpers/TestData.cs). 
The methods available are:
* `public static string GetFilePath(string searchPattern)`.
* `public static string[] GetFilePaths(string searchPattern = "")`
* `public static string GetFileContent(string searchPattern)`
* `public static bool EnsureFileDeleted(string searchPattern)`
* `public static void DeleteDirectoryAndAnyContent(string topDirPath)`
* `public static void DeleteAllFilesAndSubDirsInDir(string topDirPath)`
* `public static string GetTestDataDir(string alternateTestDir = TestFileDirectoryName, Assembly callingAssembly = null)`
* `public static string GetCallingAssemblyTopLevelDir(Assembly callingAssembly = null)`