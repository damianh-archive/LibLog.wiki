Copy [LibLog.cs][1] into your library and manually change the namespace OR [install the nuget package][0] which contains the source and which will automatically set the namespace to your project's root namespace (if using Visual Studio).

[0]: https://www.nuget.org/packages/LibLog
[1]: https://github.com/damianh/LibLog/blob/master/src/LibLog/LogProvider.cs.pp


#### Using a logger _inside_ your library

```csharp
public class MyClass
{
    private static readonly ILog Logger = LogProvider.For<MyClass>(); 
    
    public MyClass()
    {
        using(LogProvider.OpenNestedContext("message"))
        using(LogProvider.OpenMappedContext("key", "value"))
        {
            Logger.Info(....);
        }
    }
}
```

By default only your code will only be able to get a logger from _within_ your library (assuming it's a single assembly). This is by design to prevent consumers of your library creating unintended coupling your library's log provider.

From _their_ perspective, intellisense will look like this:

![](https://github.com/damianh/LibLog/blob/master/docs/external_intellisense.png)

If you have a scenario where you have a single "core" project in a solution and you want LibLog's various `GetLogger()` methods available to other projects in your solutions, consider first using `[InternalsVisibleTo]` attribute.

Alternatively you may optionally make the various `GetLogger()` public by defining `LIBLOG_PUBLIC` conditional compilation symbol. Your consumer's intellisense will look like this:

![](https://github.com/damianh/LibLog/blob/master/docs/internal_intellisense.png)

** Be wary though of your consumers potentially creating unintended coupling your library's log provider. **

#### Diagnostic Contexts

Diagnostic contexts can be opened from the `LogProvider`:

            using (logProvider.OpenNestedContext("nestedmessage"))
            {
                //...
            }

            using (logProvider.OpenMappedContext("key", "value"))
            {
                //...
            }


