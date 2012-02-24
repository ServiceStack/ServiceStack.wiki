In the service implementation you can return any response DTO or a [HttpResult](https://github.com/ServiceStack/ServiceStack/blob/746ca889dfba1c76a2ac9c4c632c3f06feb52eeb/src/ServiceStack.Common/Web/HttpResult.cs)/[HttpError](https://github.com/ServiceStack/ServiceStack/blob/master/src/ServiceStack.Common/Web/HttpError.cs). The advantages when using `HttpResult`/`HttpError` are:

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

***

**Alternatively, you can also return a `string`, `stream` or even `byte[]`:**

```csharp
public class HelloService : RestServiceBase<Hello>
{ 
    public object override OnGet(Hello request) 
    { 
        return "Hello string";
    } 
} 
```




