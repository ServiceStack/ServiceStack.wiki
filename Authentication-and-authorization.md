# Authentication and authorization in ServiceStack

Built into ServiceStack is an optional Authentication feature you can use to add Authentication to your services by providing web services to Authenticate existing users, Register new users as well Assign/UnAssign Roles to existing users (if you need them). It's highly pluggable and customizable where you can plug-in your own Auth logic, change the caching and session providers as well as what RDBMS is used to persist UserAuth data.

The high-level overview below shows how all the different parts fit together, which parts are customizable and at what level.

![Authentication Overview](http://servicestack.net/files/auth-overview.png)

### Auth Providers

From the overview we can see the built-in AuthProviders that are included:

  * **Credentials** - For authenticating with username/password credentials by posting to the `/auth/credentials` service
  * **Basic Auth** - Allowing users to authenticate with Basic Authentication
  * **Digest Auth** - Allowing users to authenticate with HTTP Digest Authentication 
  * **Custom Credentials** - By inheriting CredentialAuthProvider and providing your own Username/Password `TryAuthenticate` implementation
  * **Twitter OAuth** ([open standard for authorization](http://en.wikipedia.org/wiki/OAuth)) - Allow users to Register and Authenticate with Twitter
  * **Facebook OAuth** - Allow users to Register and Authenticate with Facebook 

### [OpenId Auth Providers](https://github.com/ServiceStack/ServiceStack/wiki/OpenId)

The [ServiceStack.Authentication.OpenId](https://nuget.org/packages/ServiceStack.Authentication.OpenId) NuGet package provides OpenId Auth Providers support to ServiceStack that includes:

  * **Google OpenId** - Allow users to Register and Authenticate with Google
  * **Yahoo OpenId** - Allow users to Register and Authenticate with Yahoo
  * **MyOpenId** - Allow users to Register and Authenticate with MyOpenId
  * **OpenId** - Allow users to Register and Authenticate with **any** custom OpenId provider

Find more info about [OpenId 2.0 providers on the wiki](https://github.com/ServiceStack/ServiceStack/wiki/OpenId).

By default the `CredentialsAuthProvider` and `BasicAuthProvider` validate against users stored in the UserAuth repository. The registration service at `/register` allow users to register new users with your service and stores them in your preferred `IUserAuthRepository` provider (below). The [SocialBootstrapApi](https://github.com/ServiceStack/SocialBootstrapApi) uses this to allow new users (without Twitter/Facebook accounts) to register with the website.

A good starting place to create your own Auth provider that relies on username/password validation is to subclass `CredentialsAuthProvider` and override the `bool TryAuthenticate(service, username, password)` hook so you can add in your own implementation. If you want to make this available via BasicAuth as well you will also need to subclass `BasicAuthProvider` with your own custom implementation.

### UserAuth Persistence - the [IUserAuthRepository](https://github.com/ServiceStack/ServiceStack/blob/master/src/ServiceStack.ServiceInterface/Auth/IUserAuthRepository.cs)

The Authentication module allows you to use your own persistence back-ends but for the most part you should be able to use one of the existing InMemory, Redis, OrmLite, MongoDB or NHibernate adapters. Use the OrmLite or NHibernate adapter if you want to store the Users Authentication information in any of the RDBMS's that [OrmLite](https://github.com/ServiceStack/ServiceStack.OrmLite) supports, which as of this writing includes Sql Server, Sqlite, MySql, PostgreSQL and Firebird. 

  - **OrmLite**: `OrmLiteAuthRepository` in [ServiceStack](https://nuget.org/packages/ServiceStack)
  - **Redis**: `RedisAuthRepository` in [ServiceStack](https://nuget.org/packages/ServiceStack)
  - **In Memory**: `InMemoryAuthRepository` in [ServiceStack](https://nuget.org/packages/ServiceStack)
  - **Mongo DB**: `MongoDBAuthRepository` in [ServiceStack.Authentication.MongoDB](https://nuget.org/packages/ServiceStack.Authentication.MongoDB)
  - **Raven DB**: `RavenUserAuthRepository` in [ServiceStack.Authentication.RavenDB](https://nuget.org/packages/ServiceStack.Authentication.RavenDB)
  - **NHibernate**: `NHibernateUserAuthRepository` in [ServiceStack.Authentication.NHibernate](https://nuget.org/packages/ServiceStack.Authentication.NHibernate)

### Caching / Sessions - the [ICacheClient](https://github.com/ServiceStack/ServiceStack/blob/master/src/ServiceStack.Interfaces/CacheAccess/ICacheClient.cs)

Once authenticated the **AuthUserSession** model is populated and stored in the Cache using one of ServiceStack's [supported Caching providers](https://github.com/ServiceStack/ServiceStack/wiki/Caching). ServiceStack's Sessions simply uses the `ICacheClient` API so any new provider added can be used for both Session and Caching options. Which currently include the following implementations:

  - **In Memory**: `MemoryCacheClient` in [ServiceStack](https://nuget.org/packages/ServiceStack)
  - **Redis**: `RedisClient`, `PooledRedisClientManager` or `BasicRedisClientManager` in [ServiceStack.Redis](https://nuget.org/packages/ServiceStack.Redis)
  - **Memcached**: `MemcachedClientCache` in [ServiceStack.Caching.Memcached](https://nuget.org/packages/ServiceStack.Caching.Memcached)
  - **Azure**: `AzureCacheClient` in [ServiceStack.Caching.Azure](https://nuget.org/packages/ServiceStack.Caching.Azure)

The Auth Feature also allows you to specify your own custom `IUserAuthSession` type so you can attach additional metadata to your users session which will also get persisted and hydrated from the cache. 

ServiceStack's Authentication, Caching and Session providers are completely new, clean, dependency-free testable APIs that doesn't rely on and is devoid of ASP.NET's existing membership, caching or session provider models. 

## General

ServiceStack supports basic authentication and OAuth authentication out of the box. You can read more about Basic and OAuth authentication at Wikipedia:

> - http://en.wikipedia.org/wiki/Basic_access_authentication
> - http://en.wikipedia.org/wiki/OAuth

***

The [Social Bootstrap API example](https://github.com/ServiceStack/SocialBootstrapApi), specifically the [AppHost class](https://github.com/ServiceStack/SocialBootstrapApi/blob/master/src/SocialBootstrapApi/App_Start/AppHost.cs), shows ways to configure various authentication options. Another good source for ways to configure Authentication is the [AuthTests unit test](https://github.com/ServiceStack/ServiceStack/blob/master/tests/ServiceStack.WebHost.Endpoints.Tests/AuthTests.cs)

The minimum configuration needed to get Basic Authentication up and running is the following in the AppHost.Config() (taken from the [AuthTests unit test ](https://github.com/ServiceStack/ServiceStack/blob/master/tests/ServiceStack.WebHost.Endpoints.Tests/AuthTests.cs)) :

```csharp
public override void Configure(Container container)
{
    Plugins.Add(new AuthFeature(() => new AuthUserSession(), new IAuthProvider[] {
            new BasicAuthProvider()
        }));

    container.Register<ICacheClient>(new MemoryCacheClient());
    var userRep = new InMemoryAuthRepository();
    container.Register<IUserAuthRepository>(userRep);

    //Add a user for testing purposes
    string hash;
    string salt;
    new SaltedHash().GetHashAndSaltString(Password, out hash, out salt);
    userRep.CreateUserAuth(new UserAuth {
	        Id = 1,
	        DisplayName = "DisplayName",
	        Email = "as@if.com",
	        UserName = UserName,
	        FirstName = "FirstName",
	        LastName = "LastName",
	        PasswordHash = hash,
	        Salt = salt,
    }, Password);
}
```

This gives you Basic Authentication for all DTOs and Services which require authentication (see below for making DTOs and services require authentication). 

However this code specifies that both the CacheClient and UserAuthRepository used are in-memory. Once you've got this working you'll probably want to use a different implementation of `IUserAuthRepository`. ServiceStack provides both [Redis](https://github.com/ServiceStack/ServiceStack/blob/master/src/ServiceStack.ServiceInterface/Auth/RedisAuthRepository.cs) and [OrmLite](https://github.com/ServiceStack/ServiceStack/blob/master/src/ServiceStack.ServiceInterface/Auth/OrmLiteAuthRepository.cs) implementations out the box. You are also free to create your own implementation (just remember to register it in the container). 

You may also want to provide a different implementation of `ICacheClient`. Cache clients are discussed more below.

***

The classes in ServiceStack have been designed to provide default behaviour out the box (convention over configuration). They are also highly customisable. Both the default [BasicAuthProvider](https://github.com/ServiceStack/ServiceStack/blob/master/src/ServiceStack.ServiceInterface/Auth/BasicAuthProvider.cs) and [CredentialsAuthProvider](https://github.com/ServiceStack/ServiceStack/blob/master/src/ServiceStack.ServiceInterface/Auth/CredentialsAuthProvider.cs) (which it extends) can be extended, and their behaviour overwritten. An example is below:

```csharp
using ServiceStack.ServiceInterface;
using ServiceStack.ServiceInterface.Auth;

public class CustomCredentialsAuthProvider : CredentialsAuthProvider
{
    public override bool TryAuthenticate(IServiceBase authService, string userName, string password)
    {
        //Add here your custom auth logic (database calls etc)
        //Return true if credentials are valid, otherwise false
    }

    public override void OnAuthenticated(IServiceBase authService, IAuthSession session, IOAuthTokens tokens, Dictionary<string, string> authInfo)
    {
        //Fill the IAuthSession with data which you want to retrieve in the app eg:
        session.FirstName = "some_firstname_from_db";
        //...
            
        //Important: You need to save the session!
        authService.SaveSession(session, SessionExpiry);
    }
}
```
 
Then you need to register your custom credentials auth provider: 
 
```csharp
    //Register all Authentication methods you want to enable for this web app.
    Plugins.Add(new AuthFeature(() => new AuthUserSession(),
        new IAuthProvider[] {
	    new CustomCredentialsAuthProvider(), //HTML Form post of UserName/Password credentials
        }
    ));
```

By default the AuthFeature plugin automatically registers the following (overrideable) Service Routes:
```csharp
new AuthFeature = {
  ServiceRoutes = new Dictionary<Type, string[]> {
    { typeof(AuthService), new[]{"/auth", "/auth/{provider}"} },
    { typeof(AssignRolesService), new[]{"/assignroles"} },
    { typeof(UnAssignRolesService), new[]{"/unassignroles"} },
  }
};
```
e.g. The `AuthService` is registered at paths `/auth` and `/auth/{provider}` where the Provider maps to the `IAuthProvider.Provider` property of the registered AuthProviders. The urls for clients authenticating against the built-in AuthProviders are:

  * /auth/credentials - CredentialsAuthProvider
  * /auth/basic - BasicAuthProvider
  * /auth/twitter - TwitterAuthProvider
  * /auth/facebook - FacebookAuthProvider
  * /auth/googleopenid - GoogleOpenIdOAuthProvider
  * /auth/yahooopenid - YahooOpenIdOAuthProvider
  * /auth/myopenid - MyOpenIdOAuthProvider
  * /auth/openid - OpenIdOAuthProvider (Any Custom OpenId provider)

***
e.g. to Authenticate with your CustomCredentialsAuthProvider (which inherits from CredentialsAuthProvider) you would POST:

`POST` localhost:60339/auth/credentials?format=json

    {
        "UserName": "admin",
        "Password": "test"
        "RememberMe": true
    }

When the client now tries to authenticate with the request above and the auth succeeded, the client will retrieve some cookies with a session id which identify the client on each webservice call.

But how does ServiceStack remember which session id belongs to which client?  
For this purpose, ServiceStack uses an [ICacheClient](https://github.com/ServiceStack/ServiceStack/blob/master/src/ServiceStack.Interfaces/CacheAccess/ICacheClient.cs).
A cache client is actually a simple key/value-store. When the cache client is used to save client session, the key is the session id and the value is an instance of the interface [IAuthSession](https://github.com/ServiceStack/ServiceStack/blob/master/src/ServiceStack.ServiceInterface/Auth/IAuthSession.cs). 

The [IAuthSession](https://github.com/ServiceStack/ServiceStack/blob/master/src/ServiceStack.ServiceInterface/Auth/IAuthSession.cs) can be accessed inside a ServiceStack service:

```csharp
public class SecuredService : Service
{
    public object Get(Secured request)
    {
        IAuthSession session = this.GetSession();
        return new SecuredResponse() { Test = "You're" + session.FirstName };
    }
}
```

ServiceStack uses the CacheClient which was registered in the IoC container:

```csharp
//Register a external dependency-free 
container.Register<ICacheClient>(new MemoryCacheClient() { FlushOnDispose = false });
//Configure an alt. distributed peristed cache that survives AppDomain restarts. e.g Redis
//container.Register<IRedisClientsManager>(c => new PooledRedisClientManager("localhost:6379"));
```

> **Tip:** If you've got multiple servers which run the same ServiceStack service, you can use Redis to share the sessions between these servers.

***

Please look at [SocialBootstrapApi](https://github.com/ServiceStack/SocialBootstrapApi/tree/master/src/SocialBootstrapApi) to get a full example.

> Of course you can also implement your own - custom - authentication mechanism. You aren't forced to use the built-in ServiceStack auth mechanism.

## The `Authenticate` attribute

But how does ServiceStack know, which service needs authentication?
This happens with the [AuthenticateAttribute](https://github.com/ServiceStack/ServiceStack/blob/master/src/ServiceStack.ServiceInterface/AuthenticateAttribute.cs).

You simply have to mark your request dto with this attribute:

```csharp
//Authentication for all HTTP methods (GET, POST...) required
[Authenticate]
public class Secured
{
    public bool Test { get; set; }
}
```

Now this service can only be accessed if the client is authenticated:

```csharp
public class SecuredService : Service
{
    public object Get(Secured request)
    {
        IOAuthSession session = this.GetSession();
        return new SecuredResponse() { Test = "You're" + session.FirstName };
    }

    public object Put(Secured request)
    {
        return new SecuredResponse() { Test = "Valid!" };
    }

    public object Post(Secured request)
    {
        return new SecuredResponse() { Test = "Valid!" };
    }

    public object Delete(Secured request)
    {
        return new SecuredResponse() { Test = "Valid!" };
    }
}
```

If you want, that authentication is only required for GET and PUT requests for example, you have to provide some extra parameters to the `Authenticate` attribute.

```csharp
[Authenticate(ApplyTo.Get | ApplyTo.Put)] 
```

Of course `Authenticate` can also be placed on top of a service instead on top of a DTO, because it's a normal [filter attribute](https://github.com/ServiceStack/ServiceStack/wiki/Filter-attributes).

## The `RequiredRole` and `RequiredPermission` attributes

ServiceStack also includes a built-in permission based authorization mechanism. More details about how Roles and Permissions work is in this [StackOverflow Answer](http://stackoverflow.com/questions/12095094/servicestack-web-services-security/12096813#12096813).

Your request DTO can require specific permissions:

```csharp
[Authenticate]
//All HTTP (GET, POST...) methods need "CanAccess"
[RequiredRole("Admin")]
[RequiredPermission("CanAccess")]
[RequiredPermission(ApplyTo.Put | ApplyTo.Post, "CanAdd")]
[RequiredPermission(ApplyTo.Delete, "AdminRights", "CanDelete")]
public class Secured
{
    public bool Test { get; set; }
} 
```

Now the client needs the permissions...

- "CanAccess" to make a GET request
- "CanAccess", "CanAdd" to make a PUT/POST request
- "CanAccess", "AdminRights" and "CanDelete" to make a DELETE request

Normally ServiceStack calls the method `bool HasPermission(string permission)` in [IAuthSession](https://github.com/ServiceStack/ServiceStack/blob/master/src/ServiceStack.ServiceInterface/Auth/IAuthSession.cs). This method checks if the list `List<string> Permissions` in [IAuthSession](https://github.com/ServiceStack/ServiceStack/blob/master/src/ServiceStack.ServiceInterface/Auth/IAuthSession.cs) contains the required permission.

> [IAuthSession](https://github.com/ServiceStack/ServiceStack/blob/master/src/ServiceStack.ServiceInterface/Auth/IAuthSession.cs) is stored in a cache client as explained above

You can fill this list in the method `OnAuthenticated` you've overriden in the first part of this tutorial.

As with `Authenticate`, you can mark services (instead of DTO) with `RequiredPermission` attribute, too.

## Enabling Authentication at different levels

### Using the [Authenticate] Attribute

You can protect services by adding the `[Authenticate]` attribute on either the Action:

```csharp
    class MyService : Service {
        [Authenticate] 
        public object Get(Protected request) { ... }
    }
```

The Request DTO

```csharp
    [Authenticate] 
    class Protected { ... }
```

Or the service implementation

```csharp
    [Authenticate] 
    class MyService : Service {
        public object Get(Protected request) { ... }
    }
```

Or by inheriting from a base class

```csharp
    [Authenticate] 
    class MyServiceBase : Service { ... }

    class MyService : MyServiceBase {
        public object Get(Protected request) { ... }
    }
```

### Using a Global Request Filter

Otherwise you can use a [global Request Filter](https://github.com/ServiceStack/ServiceStack/wiki/Request-and-response-filters) if you wanted to restrict all requests any other way, e.g something like:

```csharp
    appHost.RequestFilters.Add((httpReq, httpResp, requestDto) =>
    {
        if (IsAProtectedPath(httpReq.PathInfo)) {
           new AuthenticateAttribute()
             .Execute(httpReq, httpResp, requestDto);
        }
    });
```
## Extending User Auth tables

The different customization and extension points and strategies to extend the UserAuth tables with your own data are further explained in this [StackOverflow answer](http://stackoverflow.com/a/11118747/85785).

<a name="community"></a>
## Community Resources

  - [A Step by Step guide to create a Custom IAuthProvider](http://enehana.nohea.com/general/customizing-iauthprovider-for-servicestack-net-step-by-step/) by [@rngoodness](https://twitter.com/rngoodness)
  - [Simple API Key Authentication With ServiceStack](http://rossipedia.com/blog/2013/03/06/simple-api-key-authentication-with-servicestack/) by [@rossipedia](https://twitter.com/rossipedia)
  - [CORS BasicAuth on ServiceStack with custom authentication](http://joeriks.com/2013/01/12/cors-basicauth-on-servicestack-with-custom-authentication/) by [@joeriks](https://twitter.com/joeriks)
  - [Authenticating ServiceStack REST API using HMAC](http://jokecamp.wordpress.com/2012/12/16/authenticating-servicestack-rest-api-using-hmac/) by [@jokecamp](https://twitter.com/jokecamp)
  - [Servicestack Credentials Authentication and EasyHttp of course: Part 1](http://blogs.lessthandot.com/index.php/DesktopDev/MSTech/servicestack-credentialsauthentication-and-easyhtpp-of) by [@chrissie1](https://twitter.com/chrissie1)
  - [Servicestack Credentials Authentication and EasyHttp of course: Part 2](http://blogs.lessthandot.com/index.php/DesktopDev/MSTech/servicestack-credentialsauthentication-and-easyhtpp-of-1) by [@chrissie1](https://twitter.com/chrissie1)
  - [Servicestack Credentials Authentication and EasyHttp of course: Part 3](http://blogs.lessthandot.com/index.php/DesktopDev/MSTech/servicestack-credentialsauthentication-and-easyhtpp-of-2) by [@chrissie1](https://twitter.com/chrissie1)

