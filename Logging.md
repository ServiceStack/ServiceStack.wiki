## ServiceStack.Logging - an implementation-free logging interface for your app logic to bind to

Even in the spirit of **Bind to interfaces, not implemenations**, many .NET projects still have
a hard dependency to [log4net](http://logging.apache.org/log4net/index.html). 

Although log4net is the standard for logging in .NET, potential problems can arise from your libraries having a hard dependency on it:

* Your library needs to be shipped with a third-party dependency
* Potential conflicts can occur when different libraries have dependency on different versions of log4net (e.g. the 1.2.9 / 1.2.10 dependency problem).
* You may want to use a different logging provider (i.e. network distributed logging)
* You want your logging for Unit and Integration tests to redirect to the Console or Debug logger without any configuraiton.

[ServiceStack.Logging solves](https://github.com/ServiceStack/ServiceStack.Logging) these problems by providing an implementation-free ILog interface that your application logic can bind to 
where your Application Host project can bind to the concrete logging implementation at deploy or runtime.

[ServiceStack.Logging solves](https://github.com/ServiceStack/ServiceStack.Logging) also includes adapters for the following logging providers (just _copy2paste_ the provider you want):

* [Log4Net 1.2.10+](https://github.com/ServiceStack/ServiceStack.Logging/tree/master/src/ServiceStack.Logging.Log4Net)
* [Log4Net 1.2.9](https://github.com/ServiceStack/ServiceStack.Logging/tree/master/src/ServiceStack.Logging.Log4Netv129)
* [NLog](https://github.com/ServiceStack/ServiceStack.Logging/tree/master/src/ServiceStack.Logging.NLog)
* [EventLog](https://github.com/ServiceStack/ServiceStack.Logging/tree/master/src/ServiceStack.Logging.EventLog)
* [Elmah](https://github.com/ServiceStack/ServiceStack.Logging/tree/master/src/ServiceStack.Logging.Elmah)

# Usage Examples

Once on your App Startup, either In your AppHost.cs or Global.asax file inject the concrete logging implementation that your app should use, e.g.

## Log4Net
```csharp
    LogManager.LogFactory = new Log4NetFactory(true); //Also runs log4net.Config.XmlConfigurator.Configure()
```

## Event Log
```csharp
    LogManager.LogFactory = new EventLogFactory("ServiceStack.Logging.Tests", "Application");
```

Then your application logic can bind to and use a lightweight implementation-free ILog which at runtime will be an instance of the concrete implementation configured in your host:

```csharp
    ILog log = LogManager.GetLogger(GetType());

    log.Debug("Debug Event Log Entry.");
    log.Warn("Warning Event Log Entry.");
```
