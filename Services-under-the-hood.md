## Return types

In the service implementation you can return any response DTO or if you want a [HttpResult](https://github.com/ServiceStack/ServiceStack/blob/746ca889dfba1c76a2ac9c4c632c3f06feb52eeb/src/ServiceStack.Common/Web/HttpResult.cs). The advantage when using `HttpResult` is that you can define the [HTTP status code](http://www.w3.org/Protocols/rfc2616/rfc2616-sec10.htm):

```csharp
var responseDto;
return new HttpResult(responseDto, HttpStatusCode.Conflict)
```

> Note: An exception will be thrown at client side if the `HTTP status code` is >= 400.