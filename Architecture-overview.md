Ultimately behind-the-scenes ServiceStack is just built on top of a set of Raw ASP.NET [IHttpHandler's](http://msdn.microsoft.com/en-us/library/system.web.ihttphandler.aspx). 
The entry point for all ASP.NET and HttpListener requests is in the [ServiceStackHttpHandlerFactory](https://github.com/ServiceStack/ServiceStack/blob/master/src/ServiceStack/WebHost.EndPoints/ServiceStackHttpHandlerFactory.cs) whose purpose is to return the appropriate IHttpHandler for the incoming request.

ServiceStack's logical architecture is captured below:

![ServiceStack Logical Architecture View](http://www.servicestack.net/files/servicestack-logical-view-01.png) 

There are 2 distinct modes in any ServiceStack application:

1. AppHost Setup and Configuration - Only done once for all services. Run only once on App StartUp.
1. Runtime - Run on every request: uses dependencies, plugins, etc. defined in the AppHost. Each new request re-binds all IOC dependencies to a new service instance which gets disposed at the end of each request.

The implementation of this can be visualized below:

![ServiceStack Overview](http://www.servicestack.net/files/servicestack-overview-01.png)

After the IHttpHandler is returned, it gets executed with the current ASP.NET or HttpListener request wrapped in a common [IHttpRequest](https://github.com/ServiceStack/ServiceStack/blob/master/src/ServiceStack.Interfaces/ServiceHost/IHttpRequest.cs) instance. 

The implementation of [RestHandler](https://github.com/ServiceStack/ServiceStack/blob/master/src/ServiceStack/WebHost.EndPoints/RestHandler.cs) shows what happens during a typical ServiceStack request:

![ServiceStack Request Pipeline](http://www.servicestack.net/files/servicestack-overview-02.png)