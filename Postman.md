## [Postman](http://www.getpostman.com/)

The [Postman Rest Client](http://www.getpostman.com/) is a very popular and easy to use HTTP Request composer that makes it easy to call web services, similar to [Fiddler's Composer](https://www.blackbaud.com/files/support/guides/infinitydevguide/Subsystems/inwebapi-developer-help/Content/InfinityWebAPI/coUsingFiddlerCreateHTTPRequest.htm). It also provides as an alternative for autogenerating API documentation to [ServiceStack's Swagger support](https://github.com/ServiceStack/ServiceStack/wiki/Swagger-API) that makes it easier to call existing services but does require users to install the [Postman Rest Client](http://www.getpostman.com/).

Support for Postman is is built into ServiceStack and can be enabled by registering the Plugins below:

```csharp
Plugins.Add(new PostmanFeature());
Plugins.Add(new CorsFeature());
```

> Note: As Postman makes cross-site requests, is also requires CORS support. 

Once enabled, a link with appear in your metadata page:

![Postman Metadata link](https://raw.githubusercontent.com/ServiceStack/Assets/master/img/release-notes/postman-metadata.png)

### Importing the Postman Collection

By default the link to the Postman JSON metadata collection is at `/postman`, this url can be imported into postman by clicking on **import collections**:

![Postman Import Icon](https://raw.githubusercontent.com/ServiceStack/Assets/master/img/wikis/postman-import-link.png)

This will open up the import dialog, where you can paste the metadata url and click **Import**:

![Postman Import Dialog](https://raw.githubusercontent.com/ServiceStack/Assets/master/img/wikis/postman-import.png)

### Available Routes 

Once imported it will populate a list of available operations that can be selected and easily called from within the Postman UI. Just like the [Swagger Support](https://github.com/ServiceStack/ServiceStack/wiki/Swagger-API) the list of operations returned respects the [Restriction Attributes](https://github.com/ServiceStack/ServiceStack/wiki/Restricting-Services) and only shows the operations each user is allowed to see. The operations returned also favour custom user-defined routes, when none exists it will fallback to use the [pre-defined routes](https://github.com/ServiceStack/ServiceStack/wiki/Routing#pre-defined-routes).

### Label Customization

The label for each operation can be further customized using the `?label` query string param whose preferred style which can vary depending on the granularity and naming of your Request DTO's, and whether they have custom routes defined on them. 

![Postman Label Styles](https://raw.githubusercontent.com/ServiceStack/Assets/master/img/wikis/postman-labels.png)

The screenshot above shows an example of importing the same service with the different label styles below: 

 - [/postman?label=route](https://benchmarks.servicestack.net/postman?label=route)
 - [/postman?label=type](https://benchmarks.servicestack.net/postman?label=type)

The `label` param accepts a collection of string tokens that controls how the label is formatted.The `type` and `route` are special tokens that get replaced by the **Request DTO name** and **Route** respectively. Everything else are just added string literals including the `+` character which is just a url-encoded version of the ` ` space character.

Here are some examples using the example definition below:

```csharp
[Route("/contacts/{Id}")]
public class GetContact { ... }
```

<table>
<tr>
    <td><b>/postman?label=type</b></td>
    <td>GetContact</td>
</tr>
<tr>
    <td><b>/postman?label=route</b></td>
    <td>/contacts/{Id}</td>
</tr>
<tr>
    <td><b>/postman?label=type:english</b></td>
    <td>Get contact</td>
</tr>
<tr>
    <td><b>/postman?label=type:english,+(,route,)</b></td>
    <td>Get contact (/contacts/{Id})</td>
</tr>
</table>

#### Specifying the Default Label Format

The default label format can also be configured when registering the Postman plugin, e.g:

```csharp
Plugins.Add(new PostmanFeature { 
    DefaultLabelFmt = new List<string> { "type:english", " ", "route" }
});
```

## Calling Services

Calling Services is as easy as selecting the service you want to call, filling in the parameters you want to call it with then clicking **Send**. At a mimimum you want to specify values for all the path variables in the `/pathInfo` which are prefixed with a colon followed by its name, e.g: `:VariableName`

![Call Service in Postman](https://raw.githubusercontent.com/ServiceStack/Assets/master/img/wikis/postman-call-searchtestresults.png)

The Path Info variables appear first in the list of available **URL params** for each service, as seen with **TestPlanId** above. By default each variable is seeded with its type. Any variables defined on the /pathinfo are sent on the pathinfo whilst other variables in a `GET` request are sent on the Query String. `POST` requests also allow sending parameters as **form-data**.

### Support for authenticated requests

Calling authentication-only services can be done with the `/postman?exportSession=true` parameter which will redirect to a url that captures your session cookies into a deep-linkable url like `/postman?ssopt=temp&ssid={key}&sspid={key}` that can be copied into Postman.

This lets you replace your session cookies with the session ids on the url, effectively allowing you to take over someone elses session, in this case telling Postman to make requests on your behalf using your authenticated session cookies. 

As this functionality is potentially dangerous it's only enabled by default in **DebugMode** but can be overridden with:

```csharp
Plugins.Add(new PostmanFeature { 
    EnableSessionExport = true
});
```

## Other PostmanFeature options

Like all [ServiceStack plugins](https://github.com/ServiceStack/ServiceStack/wiki/Plugins) the available options for each Feature is available on the Plugin itself:

### Registering at a custom path

Hosting the postman metadata collection on an alternate path to `/postman`, e.g:

```csharp
Plugins.Add(new PostmanFeature { 
    AtRestPath = "/alt-postman-link"
});
```

### Sending Custom HTTP Headers

You can get Postman to send custom HTTP Headers with each request by specifying it on `Headers`, e.g:

```csharp
Plugins.Add(new PostmanFeature { 
    Headers = "Accept: application/json\nX-Custom-Header: Value",
});
```

By default the Postman feature specifies `Accept: application/json` as the default header which ensures each request returns its response as JSON.

### Friendly Type Names

You can customize the friendly aliases returned for Request DTO Property Types visible to external users by adding them to the `FriendlyTypeNames` Dictionary. E.g. we can show `DateTime` types as `Date` in Postmans UI with:

```csharp
Plugins.Add(new PostmanFeature { 
    FriendlyTypeNames = { {"DateTime", "Date"} },
});
```