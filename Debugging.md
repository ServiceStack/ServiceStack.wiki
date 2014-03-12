### Debugging Source Symbols in NuGet packages

It's possible to debug into the ServiceStack source code when using the ServiceStack NuGet packages. You can enable this after [enabling SymbolSource integration in VisualStudio](http://www.symbolsource.org/Public/Home/VisualStudio):

  1. Go to `Tools -> Options -> Debugger -> General`
  2. Uncheck **Enable Just My Code**, **Enable .NET Framework source stepping** and **Require source files to exactly match the original version**
  3. Check **Enable source server support**
  4. In the `Tools -> Options -> Debugger -> Symbols` dialog, under the **Symbol file (.pdb) locations** section by clicking the New Folder icon and add the following urls (in order):
    - http://referencesource.microsoft.com/symbols
    - http://srv.symbolsource.org/pdb/Public
    - http://srv.symbolsource.org/pdb/MyGet
    - http://msdl.microsoft.com/download/symbols

And with that you should now be able to debug into the source code of any NuGet package (who publishes their Symbols) directly from within your application!

## Configuration

### DebugMode

ServiceStack allows additional debug information when in **DebugMode**, which is automatically set by default in Debug builds or explicitly with:

```csharp
SetConfig(new HostConfig { DebugMode = true });
```

In addition, users with the **Admin** role or Requests with an **AuthSecret** can also view Debug Info in production.

### Admin Role

Users in the `Admin` role have super-user access giving them access to any services or plugins protected with Roles and Permissions.

### AuthSecret

You can use **Config.AdminAuthSecret** to specify a special string to give you admin access without having to login by adding `?authsecret=xxx` to the query string, e.g:

    SetConfig(new HostConfig { AdminAuthSecret = "secretz" });

By-pass protected services using query string:

    /my-service?authsecret=secretz

## Plugins

There are a number of plugins that can help with debugging:

### Request Info
Provides ServiceStack's Request Info feature useful for debugging requests. Just add **?debug=requestinfo** in your `/pathinfo` and ServiceStack will return a dump of all the HTTP Request parameters to help with with debugging interoperability issues. The RequestInfoFeature is only enabled for **Debug** builds.

    var feature = Plugins.FirstOrDefault(x => x is RequestInfoFeature); 
    Plugins.RemoveAll(x => x is RequestInfoFeature); 

### [Request Logger](https://github.com/ServiceStack/ServiceStack/wiki/Request-logger)

Add an In-Memory `IRequestLogger` and service with the default route at `/requestlogs` which maintains a live log of the most recent requests (and their responses). Supports multiple config options incl. Rolling-size capacity, error and session tracking, hidden request bodies for sensitive services, etc.

    Plugins.Add(new RequestLogsFeature());

The `IRequestLogger` is a great way to introspect and analyze your service requests in real-time. Here's a screenshot from the [http://bootstrapapi.apphb.com](http://bootstrapapi.apphb.com) website:

![Live Screenshot](http://www.servicestack.net/img/request-logs-01.png)

It supports multiple queryString filters and switches so you filter out related requests for better analysis and debuggability:

![Request Logs Usage](http://www.servicestack.net/img/request-logs-02.png)

The [RequestLogsService](https://github.com/ServiceStack/ServiceStack/blob/master/src/ServiceStack.ServiceInterface/Admin/RequestLogsService.cs) is just a simple C# service under-the-hood but is a good example of how a little bit of code can provide a lot of value in ServiceStack's by leveraging its generic, built-in features.