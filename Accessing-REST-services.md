## Endpoints

When you create a service, there are normally three endpoints:

- User-defined REST endpoint
- SOAP endpoint: `/servicestack/[soap11|soap12]`
- Default endpoint: `/servicestack/[xml|json|html|jsv|csv]/[syncreply|asynconeway]/[servicename]`

The preferred way to call the webservice is mostly using the REST endpoint. As you have seen, user-defined REST endpoints can be configured with the `RestService` attribute for each request DTO.

But you can also call your service by using the default endpoint, without configuring a REST url with the default endpoint.
Of course there's always the option to use the SOAP endpoint.

## Sample requests:

The possible requests for the following request DTO are:

```csharp
[RestService("/hello")
public class Hello
{
    public string Name { get; set; }
}
```

- SOAP endpoint
`POST` www.servicestack.net/ServiceStack.Hello/servicestack/soap11
```xml
<?xml version="1.0" encoding="utf-8"?>
<soap:Envelope xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns:xsd="http://www.w3.org/2001/XMLSchema" xmlns:soap="http://schemas.xmlsoap.org/soap/envelope/">
    <soap:Body>

<Hello xmlns:i="http://www.w3.org/2001/XMLSchema-instance" xmlns="http://schemas.servicestack.net/types">
  <Name>String</Name>
</Hello>

    </soap:Body>
</soap:Envelope>
```

- REST endpoint:
`POST` www.servicestack.net/ServiceStack.Hello/servicestack/hello
```js
{"Name":"World"}
```

- Default endpoint:
`POST` www.servicestack.net/ServiceStack.Hello/servicestack/json/syncreply/Hello
```js
{"Name":"World"}
```

But you don't need to pass the `Name` of the request DTO in the request body. There's also the possibility to set the value of `Name` with URL parameters (works only with REST and default endpoint of course).

- REST endpoint:
`POST` www.servicestack.net/ServiceStack.Hello/servicestack/hello?Name=World

- Default endpoint:
`POST` www.servicestack.net/ServiceStack.Hello/servicestack/json/syncreply/Hello?Name=World

You can also combine the two approaches. Last but not least there exists another way to set the value of `Name`! But this works only with the REST endpoint:

If you add the following mapping to the request DTO above:

```csharp
[RestService("/hello/{Name}")]
```

...you will be able to set the name in the URL itself, without any URL parameters:

- REST endpoint:
`GET` www.servicestack.net/ServiceStack.Hello/servicestack/hello/World

As you can see `{Name}` (in the mapping) is the placeholder for the value of the property `Name`.

> Tip: The last two approaches are mostly used for GET and DELETE requests, because often clients don't support to attach a request body for these HTTP methods.

> Tip: As you may have noticed, ServiceStack is also capable to support different formats (JSON, XML, etc). There exists another separate tutorial about formats, which you'll read soon if you follow the order of the tutorials.

## General information about clients

Of course you're not forced to use the C# and javascript clients from ServiceStack itself. As with every webservice, you can decide yourself how you'll access the webservice and in which programming language etc.