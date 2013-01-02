[Swagger](http://swagger.wordnik.com/) is a specification and complete framework implementation for describing, producing, consuming, and visualizing RESTful web services. ServiceStack implements basic API and available as a separate NuGet package: [ServiceStack.Api.Swagger](http://nuget.org/packages/ServiceStack.Api.Swagger/) or [StackExpress.Api.Swagger](http://nuget.org/packages/StackExpress.Api.Swagger/) (unstable build).

## Installation

Default configuration expects that ServiceStack services are available under '/api' path. If it's a brand new MVC project install NuGet Package: (http://nuget.org/packages/ServiceStack.Host.Mvc/) which prepares ServiceStack default services. Make sure that you added ignore for MVC routes:

```csharp

	routes.IgnoreRoute("api/{*pathInfo}"); 
```

If it's MVC4 project, then don't forget to disable WebAPI:

```csharp
//WebApiConfig.Register(GlobalConfiguration.Configuration);
```

Enable Swagger plugin in AppHost.cs with:

```csharp
    public override void Configure(Container container)
    {
        ...
        Plugins.Add(new SwaggerFeature());
	
        // uncomment CORS feature if it's has to be available from external sites 
        //Plugins.Add(new CorsFeature()); 
        ...
    }
```

Compile it. Now you can access swagger UI with:

(http://localost:port/swagger-ui/index.html)

or

(http://yoursite/swagger-ui/index.html)
