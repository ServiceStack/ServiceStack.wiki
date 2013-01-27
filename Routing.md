In its most basic form, a Route is just any string literal attributed on your Request DTO:

    [Route("/hello")]
    public class Hello { ... }

which matches: 

    /hello
    /hello?Name=XXX

### Variable place-holders

Routes can also have variable place-holders:

    [Route("/hello/{Name}")]

matches:

    /hello/foo

And will populate the public property **Name** on the Request DTO with **foo**.

*Note: The QueryString, FormData and HTTP Request Body isn't apart of the Route (i.e. only the /path/info is) but they can all be used in addition to every web service call to further populate the Request DTO.*

### Wildcard paths

Using a route with a wild card path like:

    [Route("/hello/{Name*}")]

matches any number of variable paths:

    /hello
    /hello/name
    /hello/my/name/is/ServiceStack    //Name = my/name/is/ServiceStack

[Another good use-case for when to use wildcard routes](http://stackoverflow.com/questions/7780157/multiple-optional-parameters-with-servicestack-net).

### Limiting to HTTP Verbs

If not specified Routes will match **All** HTTP Verbs. You can also limit Routes to individual Verbs, this lets you route the same path to different services, e.g:

    [Route("/contacts", "GET")]
    [Route("/contacts/{Id}", "GET")]
    public class GetContacts { ... }

    [Route("/contacts", "POST PUT")]
    [Route("/contacts/{Id}", "POST PUT")]
    public class UpdateContact { ... }

    [Route("/contacts/{Id}", "DELETE")]
    public class DeleteContact { ... }

### Fluent API

You can also use a Fluent API to register ServiceStack Routes by adding them in your `AppHost.Configure()`:

    Routes
      .Add<Hello>("/hello")
      .Add<Hello>("/hello/{Name}");

and to match only **GET** request for `/Customers?Key=Value` and `/Customers/{Id}`:

    Routes
        .Add<GetContact>("/Contacts", "GET")
        .Add<GetContact>("/Contacts/{ContactId}", "GET");

### How to Auto Register Convention-based Routes for all services

Also related to this is registering Auto routes via the [Routes.AddFromAssembly](https://github.com/ServiceStack/ServiceStack/blob/master/src/ServiceStack.ServiceInterface/ServiceRoutesExtensions.cs#L26) extension method, where this single call:

    Routes.AddFromAssembly(typeof(MyService).Assembly)

Goes through and scans all your services (in the Assemblies specified) and registers convention-based routes based on all the HTTP methods you have implemented. E.g. if your `GetContact` and `UpdateContact` services had `Id` properties it would automatically register the following routes:

    Routes
        .Add<GetContact>("/Contacts", "GET")
        .Add<GetContact>("/Contacts/{Id}", "GET")
        .Add<UpdateContact>("/Contacts", "POST PUT")
        .Add<UpdateContact>("/Contacts/{Id}", "POST PUT")
    
And if you just had a single `Contacts` REST Service with implementations for all the HTTP Verbs it would register these routes:

    Routes
        .Add<Contacts>("/Contacts", "GET POST PUT DELETE PATCH")
        .Add<Contacts>("/Contacts/{Id}", "GET POST PUT DELETE PATCH")

## Routing Resolution Order

This is described in more detail on the [New API Design wiki][4] but the weighting used to select a route is based on:

  1. Any exact Literal Matches are used first
  2. Exact Verb match is preferred over All Verbs
  3. The more variables in your route the less weighting it has
  4. When Routes have the same weight, the order is determined by the position of the Action in the service or Order of Registration (FIFO)

See the [Smart Routing](https://github.com/ServiceStack/ServiceStack/wiki/New-API) section on the wiki for examples.

### Great Performance

Since [Routing in ASP.NET MVC can be slow](http://samsaffron.com/archive/2011/10/13/optimising-asp-net-mvc3-routing) when you have a large number of Routes, it's worthwhile pointing out ServiceStack's Routing implementation is implemented with hash lookups so doesn't suffer the linear performance regression issues you might have had with MVC. So you don't have to worry about degraded performance when registering a large number of Routes.