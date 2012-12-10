Using DTOs to define your web service interface makes it possible to provide strong-typed generic service clients without any code-gen or extra build-steps, leading to a productive end-to-end type-safe communication gateway from client to server.

## REST API

In addition, the service clients also provide HTTP verbs (Get, Post & PostFile, Put, Delete) letting you call your custom user-defined routes REST-fully e.g:

### Using the [[New Api]]

```csharp
HelloResponse response = client.Get(new Hello { Name = "World!" });
response.Result.Print();
```
**Async Example**

```csharp
client.GetAsync(new Hello { Name = "World!" },
    r => r.Result.Print(), (r, ex) => { throw ex; });
```

### Alternative API

```csharp
var response = client.Get<HelloResponse>("/hello/World!");
response.Result.Print();
```
**Async Example**

```csharp
client.GetAsync<HelloResponse>("/hello/World!",
    r => r.Result.Print(), (r, ex) => { throw ex; });
```

***

## Service Client API

C#/.NET Clients can call the above Hello Service using any of the JSON, JSV, XML or SOAP Service Clients with the code below:

### Using the [[New Api]]

```csharp
var response = client.Send(new Hello { Name = "World!" });
response.Result.Print();
```

**Async Example**

```csharp
client.SendAsync(new Hello { Name = "World!" },
    r => r.Result.Print(), (r, ex) => { throw ex; });
```

### Alternative API

```csharp
var response = client.Send<HelloResponse>(new Hello { Name = "World!" });
response.Result.Print();
```

**Async Example**

```csharp
client.SendAsync<HelloResponse>(new Hello { Name = "World!" },
    r => r.Result.Print(), (r, ex) => { throw ex; });
```

The service clients use the automatic [pre-defined routes](https://github.com/ServiceStack/ServiceStack/wiki/Endpoints#) for each service.

## Authentication

ServiceStack's [Auth Tests](https://github.com/ServiceStack/ServiceStack/blob/master/tests/ServiceStack.WebHost.Endpoints.Tests/AuthTests.cs#L108) shows different ways of authenticating when using the C# Service Clients. By default BasicAuth and DigestAuth is built into the clients, e.g:

```csharp
var client = new JsonServiceClient(baseUri) {
    UserName = UserName,
    Password = Password,
};

var request = new Secured { Name = "test" };
var response = client.Send<SecureResponse>(request);    
```

Behind the scenes ServiceStack will attempt to send the request normally but when the request is rejected and challenged by the Server the clients will automatically retry the same request but this time with the Basic/Digest Auth headers.

To skip the extra hop when you know you're accessing a secure service, you can tell the clients to always send the BasicAuth header with:

```csharp
client.AlwaysSendBasicAuthHeader = true;
```

The alternative way to Authenticate is to make an explicit call to the `Auth` service (this requires CredentialsAuthProvider enabled) e.g:

```csharp
var authResponse = client.Send<AuthResponse>(new Auth {
    provider = CredentialsAuthProvider.Name,
    UserName = "user",
    Password = "p@55word",
    RememberMe = true,  //important tell client to retain permanent cookies
});

var request = new Secured { Name = "test" };
var response = client.Send<SecureResponse>(request);    
```

After a successful call to the `Auth` service the client is Authenticated and if **RememberMe** is set, the client will retain the Session Cookies added by the Server on subsequent requests which is what enables future requests from that client to be authenticated.

*** 

## Built-in Clients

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
    - [MsgPackServiceClient](https://github.com/ServiceStack/ServiceStack/wiki/MessagePack-Format)
    (uses default endpoint with **Message-Pack**)
    - [ProtoBufServiceClient](https://github.com/ServiceStack/ServiceStack/wiki/Protobuf-format)
    (uses default endpoint with **Protocol Buffers**)
- `IRestClient`
    - [JsonServiceClient](https://github.com/ServiceStack/ServiceStack/blob/master/src/ServiceStack.Common/ServiceClient.Web/JsonServiceClient.cs)
    (uses custom REST endpoint with **JSON**) - recommended
    - [JsvServiceClient](https://github.com/ServiceStack/ServiceStack/blob/master/src/ServiceStack.Common/ServiceClient.Web/JsvServiceClient.cs)
    (uses custom REST endpoint with **JSV**)
    - [XmlServiceClient](https://github.com/ServiceStack/ServiceStack/blob/master/src/ServiceStack.Common/ServiceClient.Web/XmlServiceClient.cs)
    (uses custom REST endpoint with **XML**)
    - [MsgPackServiceClient](https://github.com/ServiceStack/ServiceStack/wiki/MessagePack-Format)
    (uses default endpoint with **Message-Pack**)
    - [ProtoBufServiceClient](https://github.com/ServiceStack/ServiceStack/wiki/Protobuf-format)
    (uses default endpoint with **Protocol Buffers**)
- `IRestClientAsync`
    - [JsonRestClientAsync](https://github.com/ServiceStack/ServiceStack/blob/master/src/ServiceStack.Common/ServiceClient.Web/JsonRestClientAsync.cs) (uses custom REST endpoint with **JSON**) - recommended
    - [JsvRestClientAsync](https://github.com/ServiceStack/ServiceStack/blob/master/src/ServiceStack.Common/ServiceClient.Web/JsvRestClientAsync.cs) (uses custom REST endpoint with **JSV**)
    - [XmlRestClientAsync](https://github.com/ServiceStack/ServiceStack/blob/master/src/ServiceStack.Common/ServiceClient.Web/XmlRestClientAsync.cs) (uses custom REST endpoint with **XML**)