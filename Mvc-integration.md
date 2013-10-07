In the [README.txt][1] page when you install the [ServiceStack.Host.Mvc NuGet package][2] shows the instructions needed for installing ServiceStack with MVC, we've added an [extra line for support with MVC4][3] since it comes bundled with a conflicting WepApi.

For MVC4 applications you also need to unregister WebApi, by commenting out this line:

```csharp
//WebApiConfig.Register(GlobalConfiguration.Configuration);
```

### Initializing ServiceStack

Hosting in ASP.NET MVC is very similar to hosting in any ASP.NET framework, i.e. The ServiceStack AppHost still needs to be initialized on start up in your `Global.asax.cs` (or WebActivator), e.g:

```csharp
public class Global : System.Web.HttpApplication
{
    protected void Application_Start(object sender, EventArgs e)
    {
        new AppHost().Init();
    }
}
```

You *MUST* also register ServiceStacks `/api` path by adding the lines below to MvcApplication.RegisterRoutes(RouteCollection) in the **Global.asax**:

```csharp
routes.IgnoreRoute("api/{*pathInfo}"); 
routes.IgnoreRoute("{*favicon}", new { favicon = @"(.*/)?favicon.ico(/.*)?" }); 
```

Place them before the current entries the method.

For MVC4 applications you also need to unregister WebApi, by commenting out this line:

```csharp
//WebApiConfig.Register(GlobalConfiguration.Configuration);
```

### Inferring ServiceStack's HandlerFactoryPath (/api)

ServiceStack automatically infers the handler path based on the `<location>` tag, if there's more than one in your Web.config or there is some other issue inferring it, it can be explicitly set in `Config.ServiceStackHandlerFactoryPath`, e.g:

```csharp
SetConfig(new EndpointHostConfig { 
    ServiceStackHandlerFactoryPath = "api",
});
```

## Optional Configuration

To enable the Mini Profiler add the following lines in to MvcApplication in **Global.asax.cs**:

```csharp
protected void Application_BeginRequest(object src, EventArgs e)
{
    if (Request.IsLocal)
        ServiceStack.MiniProfiler.Profiler.Start();
}

protected void Application_EndRequest(object src, EventArgs e)
{
    ServiceStack.MiniProfiler.Profiler.Stop();
}
```

For more info on the MiniProfiler see v3.09 of the https://github.com/ServiceStack/ServiceStack/wiki/Release-Notes

The Urls for metadata page and included Services:

  * /api/metadata - Auto generated metadata pages
  * /api/hello - Simple Hello World Service see: http://www.servicestack.net/ServiceStack.Hello/
  * /api/todos - Simple REST Service see: http://www.servicestack.net/Backbone.Todos/
  * /default.htm - Backbone.js TODO application talking to the TODO REST service at /api/todos

  [1]: https://github.com/ServiceStack/ServiceStack/blob/master/NuGet/ServiceStack.Host.Mvc/content/README.txt
  [2]: https://nuget.org/packages/ServiceStack.Host.Mvc/
  [3]: https://github.com/ServiceStack/ServiceStack/blob/master/NuGet/ServiceStack.Host.Mvc/content/README.txt#L10
  [4]: http://tech.pro/tutorial/1148/your-first-rest-service-with-servicestack
  [5]: https://github.com/ServiceStack/ServiceStack/wiki
  [6]: http://aspnetwebstack.codeplex.com/workitem/935