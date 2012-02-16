Using DTOs to define your web service interface makes it possible to provide strong-typed generic service clients without any code-gen or extra build-steps, leading to a productive end-to-end type-safe communication gateway from client to server.

All REST and ServiceClients share the same interfaces (`IServiceClient`, `IRestClient` and `IRestClientAsync`) so they can easily be replaced (for increased perf/debuggability/etc) with a single line of code.

Here's a list of all built-in clients:

- `IServiceClient`
    - [Soap11ServiceClient](https://github.com/ServiceStack/ServiceStack/blob/master/src/ServiceStack.Common/ServiceClient.Web/Soap11ServiceClient.cs) (uses **SOAP 11** endpoint)
    - [Soap12ServiceClient](https://github.com/ServiceStack/ServiceStack/blob/master/src/ServiceStack.Common/ServiceClient.Web/Soap12ServiceClient.cs)
    (uses **SOAP 12** endpoint)
    - [JsonServiceClient](https://github.com/ServiceStack/ServiceStack/blob/master/src/ServiceStack.Common/ServiceClient.Web/JsonServiceClient.cs)
    (uses default endpoint with **JSON**)
    - [JsvServiceClient](https://github.com/ServiceStack/ServiceStack/blob/master/src/ServiceStack.Common/ServiceClient.Web/JsvServiceClient.cs)
    (uses default endpoint with **JSV**)
    - [XmlServiceClient](https://github.com/ServiceStack/ServiceStack/blob/master/src/ServiceStack.Common/ServiceClient.Web/XmlServiceClient.cs)
    (uses default endpoint with **XML**)
- `IRestClient`
    - [JsonServiceClient](https://github.com/ServiceStack/ServiceStack/blob/master/src/ServiceStack.Common/ServiceClient.Web/JsonServiceClient.cs)
    (uses custom REST endpoint with **JSON**) - recommended
    - [JsvServiceClient](https://github.com/ServiceStack/ServiceStack/blob/master/src/ServiceStack.Common/ServiceClient.Web/JsvServiceClient.cs)
    (uses custom REST endpoint with **JSV**)
    - [XmlServiceClient](https://github.com/ServiceStack/ServiceStack/blob/master/src/ServiceStack.Common/ServiceClient.Web/XmlServiceClient.cs)
    (uses custom REST endpoint with **XML**)
- `IRestClientAsync`
    - [JsonRestClientAsync](https://github.com/ServiceStack/ServiceStack/blob/master/src/ServiceStack.Common/ServiceClient.Web/JsonRestClientAsync.cs) (uses custom REST endpoint with **JSON**) - recommended
    - [JsvRestClientAsync](https://github.com/ServiceStack/ServiceStack/blob/master/src/ServiceStack.Common/ServiceClient.Web/JsvRestClientAsync.cs) (uses custom REST endpoint with **JSV**)
    - [XmlRestClientAsync](https://github.com/ServiceStack/ServiceStack/blob/master/src/ServiceStack.Common/ServiceClient.Web/XmlRestClientAsync.cs) (uses custom REST endpoint with **XML**)

***

C#/.NET Clients can call the above Hello Service using any of the JSON, JSV, XML or SOAP Service Clients with the code below:

```csharp
var response = client.Send<HelloResponse>(new Hello { Name = "World!" });
Console.WriteLine(response.Result);
```

**Async Example**

```csharp
client.SendAsync<HelloResponse>(new Hello { Name = "World!" },
    r => Console.WriteLine(r.Result), (r, ex) => { throw ex; });
```

The service clients use the automatic [pre-defined routes](https://github.com/ServiceStack/ServiceStack/wiki/Endpoints#) for each service.

***

In addition, the service clients also provide HTTP verbs (Get, Post & PostFile, Put, Delete) letting you call your custom user-defined routes REST-fully e.g:

```csharp
var response = client.Get<HelloResponse>("/hello/World!");
Console.WriteLine(response.Result);
```
**Async Example**

```csharp
client.GetAsync<HelloResponse>("/hello/World!",
    r => Console.WriteLine(r.Result), (r, ex) => { throw ex; });
```