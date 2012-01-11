ServiceStack is based on [http handlers](http://msdn.microsoft.com/en-us/library/system.web.ihttphandler.aspx), but ServiceStack provides a clean, dependency-free [IService<T>](https://github.com/ServiceStack/ServiceStack/blob/master/src/ServiceStack.Interfaces/ServiceHost/IService.cs) to implement your Web Services logic in. The philosophy behind this approach is that the less dependencies you have on your environment and its request context, the more testable and re-usable your services become. 

There also exists [IRestService<T>](https://github.com/ServiceStack/ServiceStack/blob/master/src/ServiceStack.Interfaces/ServiceHost/IRestService.cs), but the philosophy for this interface is the same as with `IService<T>` except that there are specific methods for each HTTP method (GET, POST...). When using `IService<T>` always the same method will be called, no matter what `HTTP method`.

> Note: You should always use `IRestService<T>` unless you want a SOAP webservice, because SOAP only supports `POST`, so `GET, PUT` etc become useless. And that's why `IRestService<T>` is useless in this case, ie you need to create a new service for each SOAP operation.


***

ServiceStack provides two base classes which implement these interfaces, as you have seen in the previous tutorials:

- [ServiceBase](https://github.com/ServiceStack/ServiceStack/blob/master/src/ServiceStack.ServiceInterface/ServiceBase.cs) implements `IService<T>`

- [RestServiceBase](https://github.com/ServiceStack/ServiceStack/blob/master/src/ServiceStack.ServiceInterface/RestServiceBase.cs) implements `IRestService<T>` or rather all interfaces which `IRestService<T>` implements.

Of course you can also create your own services by implementing these two interfaces, but in most cases that isn't necessary, so we highly recommend to use this two base classes.

## Advantages for having dependency-free services
If you don't need to access the HTTP Request context there is nothing stopping you from having your same IService<T> implementation processing requests from a message queue which we've done for internal projects (which incidentally is the motivation behind the **asynconeway** endpoint, to signal requests that are safe for deferred execution).

> Note: Documentation about message queues will follow.

### Injecting the IRequestContext into your Service
Although working in a clean-room can be ideal ideal from re-usability and testability point of view, you stand the chance of missing out a lot of the features present in HTTP.

Just like using built-in Funq IOC container, the way to tell ServiceStack to inject the request context is by implementing the [IRequiresRequestContext](https://github.com/ServiceStack/ServiceStack.Interfaces/blob/master/src/ServiceStack.ServiceHost/IRequiresRequestContext.cs) interface which will get the [IRequestContext](https://github.com/ServiceStack/ServiceStack.Interfaces/blob/master/src/ServiceStack.ServiceHost/IRequestContext.cs) inject before each request.

```csharp
	public interface IRequestContext : IDisposable
	{
		T Get<T>() where T : class;
		string IpAddress { get; }
		IDictionary<string, Cookie> Cookies { get; }
		EndpointAttributes EndpointAttributes { get; }
		IRequestAttributes RequestAttributes { get; }
		string MimeType { get; }
		string CompressionType { get; }
		string AbsoluteUri { get; }
		IFile[] Files { get; }
	}
```

> Note: `ServiceBase` and `RestServiceBase` already implement `IRequestContext.`

This will allow your services to inspect any Cookies or download any Files that were sent with the request, without creating a hard dependency.

> Note: to set Response Cookies or Headers, return the [HttpResult](https://github.com/ServiceStack/ServiceStack/blob/master/src/ServiceStack.Common/Web/HttpResult.cs) object.

# Return types

In the service implementation you can return any response DTO or if you want a [HttpResult](https://github.com/ServiceStack/ServiceStack/blob/746ca889dfba1c76a2ac9c4c632c3f06feb52eeb/src/ServiceStack.Common/Web/HttpResult.cs)/[HttpError](https://github.com/ServiceStack/ServiceStack/blob/master/src/ServiceStack.Common/Web/HttpError.cs). The advantages when using `HttpResult`/`HttpError` are:

- You can define the [HTTP status code](http://www.w3.org/Protocols/rfc2616/rfc2616-sec10.htm):
    
> **Note:** An exception will be thrown at client side if the `HTTP status code` is >= 400.
    
- You can change the response headers
- You can also set cookies with the `SetCookie` method of `HttpResult.`
- ...

```csharp
public class HelloService : RestServiceBase<Hello>
{ 
    public object override OnGet(Hello request) 
    { 
        var responseDto;
        return new HttpResult(responseDto, HttpStatusCode.Conflict)

        //or with HttpError:
        return new HttpError(System.Net.HttpStatusCode.Conflict, "SomeErrorCode");
    }
}
```

> **Tip:** You can also throw an HttpError everywhere in your code and it will behave the same as returning the http error:
`throw new HttpError(System.Net.HttpStatusCode.Conflict, "SomeErrorCode");`

Alternatively, you can also return a `string`, `stream` or even `byte[]`:

```csharp
public class HelloService : RestServiceBase<Hello>
{ 
    public object override OnGet(Hello request) 
    { 
        return "Hello string";
    } 
} 
```




