I often needed to know how long a process took. I do use [BenchmarkDotNet](https://github.com/dotnet/BenchmarkDotNet), but often I want a simpler method, and My solution is [`TimeThings`](https://github.com/JonPSmith/EfCore.TestSupport/blob/master/TestSupport/EfHelpers/TimeThings.cs). `TimeThings` is very easy to use and I usually `TimeThings` in my Xunit unit tests (it only add ~2ms. to the test), **BUT you must understand that most unit tests run in parallel, which affect the time a process takes** (see [this section]() on how to run your unit test to get a "correct" time).

## An example of using the `TimeThings` in Xunit unit tests

```c#

public class TestTimeThings(ITestOutputHelper output) 
//The ITestOutputHelper is Xunit's way to return a string to your Test Explorer
{
    [Fact]
    public void TestWithTimeThings()
    {
        //SETUP                  
        //your test setup

        //ATTEMPT
        using (new TimeThings(output))
        {
            //your process you need to test and 
        }

        //VERIFY
        //your test checks
    }
```

The default message returns a string with a time, e.g., "took 1.64 ms.", which comes up in your Test Explorer (assuming that the your process doesn't throw and Exception).