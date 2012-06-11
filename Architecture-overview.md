Ultimately behind-the-scenes ServiceStack is just built on top of a set of Raw ASP.NET [IHttpHandler's](http://msdn.microsoft.com/en-us/library/system.web.ihttphandler(v=vs.71).aspx). There are 2 distinct modes in any ServiceStack web service 1) Configuration mode, which only gets run when configuring and registering your AppHost and 2) Runtime mode which gets run on every request.

The entry point for ASP.NET and HttpListener requests is in the [ServiceStackHttpHandlerFactory](https://github.com/ServiceStack/ServiceStack/blob/master/src/ServiceStack/WebHost.EndPoints/ServiceStackHttpHandlerFactory.cs) whose purpose is to return the appropriate IHttpHandler for the incoming request.

![ServiceStack Overview](http://www.servicestack.net/files/servicestack-overview-01.png)

ServiceStack's [RestHandler](https://github.com/ServiceStack/ServiceStack/blob/master/src/ServiceStack/WebHost.EndPoints/RestHandler.cs) shows what happens during a typical ServiceStack request:

![ServiceStack Request Pipeline](http://www.servicestack.net/files/servicestack-overview-02.png)