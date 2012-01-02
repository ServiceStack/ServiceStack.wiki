As you might have seen in the last tutorials, the main configuration is made in the app host.

```csharp
//Set JSON web services to return idiomatic JSON camelCase properties	
ServiceStack.Text.JsConfig.EmitCamelCaseNames = true;
```

```csharp
//Change the default ServiceStack configuration
Feature disableFeatures = Feature.Jsv | Feature.Soap;
SetConfig(new EndpointHostConfig {
    EnableFeatures = Feature.All.Remove(disableFeatures), //all formats except of JSV and SOAP
    DebugMode = true, //Show StackTraces in service responses during development
    WriteErrorsToResponse = false, //Disable exception handling
    DefaultContentType = ContentType.Json //Change default content type,
    AllowJsonpRequests = true //Enable JSONP requests
});
```

> Note: `DebugMode` should be set to false in production because of security reasons!