ServiceStack's new **Add ServiceStack Reference** feature shows our initial support for adding generated Native Types to client VS.NET projects using [ServiceStackVS](https://github.com/ServiceStack/ServiceStack/wiki/Creating-your-first-project#step-1-download-and-install-servicestackvs) - providing a simpler, cleaner and more versatile alternative to WCF's **Add Service Reference** feature that's built into VS.NET. 

The first language supported is C#, effectively providing a flexible alternative than sharing your DTO assembly with clients, now clients can easily add a reference to a remote ServiceStack instance and update DTO's directly from within VS.NET. This also lays the groundwork and signals our approach on adding support for typed API's in other languages in future. Add a [feature request for your favorite language](http://servicestack.uservoice.com/forums/176786-feature-requests) to prioritize support for it sooner!

Our goal with Native Types is to provide an alternative for sharing DTO dlls, that can enable a better dev workflow for external clients who are now able to generate (and update) Typed APIs for your Services from a remote url - reducing the burden and effort required to consume ServiceStack Services whilst benefiting from clients native language strong-typing feedback.

## Example Usage

The easiest way to Add a ServiceStack reference to your project is to right-click on your project to bring up [ServiceStackVS's](https://github.com/ServiceStack/ServiceStack/wiki/Creating-your-first-project) `Add ServiceStack Reference` context-menu item. This opens a dialog where you can add the url of the ServiceStack instance you want to typed DTO's for, as well as the name of the T4 template that's added to your project.

[![Add ServiceStack Reference](https://raw.githubusercontent.com/ServiceStack/Assets/master/img/apps/StackApis/add-service-ref-flow.png)](https://raw.githubusercontent.com/ServiceStack/Assets/master/img/apps/StackApis/add-service-ref-flow.png)

After clicking OK, the servers DTO's and [ServiceStack.Client](https://www.nuget.org/packages/ServiceStack.Client) NuGet package are added to the project, providing an instant typed API:

[![Calling ServiceStack Service](https://raw.githubusercontent.com/ServiceStack/Assets/master/img/apps/StackApis/call-service.png)](https://raw.githubusercontent.com/ServiceStack/Assets/master/img/apps/StackApis/call-service.png)

## Consuming Services from Mobile Clients

Thanks to [ServiceStack.Client](https://www.nuget.org/packages/ServiceStack.Client) PCL Support, it can also be used from within supported client platforms. Here's a quick Android demo of adding a ServiceStack reference to [stackapis.servicestack.net](http://stackapis.servicestack.net/) and consuming one of StackApi's Services:

[![Android Add ServiceStack Reference](https://raw.githubusercontent.com/ServiceStack/ServiceStackVS/master/Images/android-add-ref-demo.gif)](https://raw.githubusercontent.com/ServiceStack/ServiceStackVS/master/Images/android-add-ref-demo.gif)

## Advantages over WCF

 - **Simple** Uses a small T4 template to save generated POCO Types. Updating as easy as re-running T4 template
 - **Versatile** Clean DTOs works in all JSON, XML, JSV, MsgPack and ProtoBuf [generic service clients](https://github.com/ServiceStack/ServiceStack/wiki/C%23-client#built-in-clients)
 - **Reusable** Generated DTO's are not coupled to any endpoint or format. Defaults are both partial and virtual for maximum re-use 
 - **Resilient** Messaging-based services offer a number of [advantages over RPC Services](https://github.com/ServiceStack/ServiceStack/wiki/Advantages-of-message-based-web-services)
 - **Flexible** DTO generation is customizable, Server and Clients can override built-in defaults
 - **Integrated** Rich Service metadata annotated on DTO's, [Internal Services](https://github.com/ServiceStack/ServiceStack/wiki/Restricting-Services) are excluded when accessed externally

### Enabled by default from v4.0.30+ ServiceStack Projects

Native Types is now available by default on all **v4.0.30+** ServiceStack projects. It can be disabled by removing the `NativeTypesFeature` plugin with:

```csharp
Plugins.RemoveAll(x => x is NativeTypesFeature);
```

### Generating Types from Metadata

Behind the scenes ServiceStack captures all metadata on your Services DTO's including Sub classes, Routes, `IReturn` marker, C# Attributes, textual Description as well as desired configuration into a serializable object model accessible from `/types/metadata`: 

#### Live examples

  - [httpbenchmarks.servicestack.net/types/metadata](https://httpbenchmarks.servicestack.net/types/metadata) ([JSON](https://httpbenchmarks.servicestack.net/types/metadata.json))
  - [stackapis.servicestack.net/types/metadata](http://stackapis.servicestack.net/types/metadata) ([JSON](http://stackapis.servicestack.net/types/metadata.json))

This model is then used to generate the generated types, which for C# is at `/types/csharp`.

#### Live examples

  - [httpbenchmarks.servicestack.net/types/csharp](https://httpbenchmarks.servicestack.net/types/csharp)
  - [stackapis.servicestack.net/types/csharp](http://stackapis.servicestack.net/types/csharp)

## Add ServiceStack Reference

With the C# code generated on the Server, the role of [ServiceStackVS's](https://github.com/ServiceStack/ServiceStack/wiki/Creating-your-first-project) **Add ServiceStack Reference** is then just to integrate the remote C# DTO's into the clients VS.NET project. The ideal solution we found was using a T4 template which also allows us to support customizing DTO's (if needed) as well as updating the DTOs when the server changes by just re-running the template.

VS.NET provides a good user experience around T4 Templates which automatically re-runs it when it detects changes as well as reports any compiler or runtime errors to the Error Console letting you quickly inspect and resolve any issues.

### How it works

The Add ServiceStack Reference dialog just takes a copy of the T4 template below (configured with the url specified) and adds it to the target project with the filename provided. It's then automatically run, letting you see the generated DTO's side-by-side. As this is all it does, it could easily be added it to your projects manually without needing [ServiceStackVS](https://github.com/ServiceStack/ServiceStackVS) installed.

As seen from the implementation below the T4 template just downloads the CSharp source code from the remote ServiceStack url, appending any user-defined options on the query string:

```csharp
<#@ template debug="false" hostspecific="false" language="C#" #>
<#@ output extension=".cs" #>
<#= DownloadCSharpDtos("http://localhost:1337/types/csharp") #>
<#+
public class CodegenOptions 
{
    bool? MakePartial;
    bool? MakeVirtual;
    bool? MakeDataContractsExtensible;
    bool? InitializeCollections;
    bool? AddReturnMarker;
    bool? AddDescriptionAsComments;
    bool? AddDataContractAttributes;
    bool? AddIndexesToDataMembers;
    bool? AddResponseStatus;
    int? AddImplicitVersion;
    string AddDefaultXmlNamespace;
}
#>

<#+
public static string DownloadCSharpDtos(string baseUrl) {
    var sb = new System.Text.StringBuilder();
    var fields = typeof(CodegenOptions).GetFields(
        System.Reflection.BindingFlags.NonPublic | 
        System.Reflection.BindingFlags.Instance);
    var config = new CodegenOptions();
    foreach (var f in fields) {
        var value = f.GetValue(config);
        if (value == null) continue;
        if (sb.Length > 0) sb.Append("&");
        sb.AppendFormat("{0}={1}", f.Name, value);
    }
    var qs = sb.ToString();
    if (qs.Length > 0) baseUrl += "?" + qs;
    return new System.Net.WebClient().DownloadString(baseUrl);
}
#>
```

## DTO Customization Options 

The T4 template allows customizations for how DTO's are generated using the typed `CodegenOptions` class. The options that were used to generate the DTO's are repeated in the header comment of the generated DTO's which when no options are specified will show you the defaults:

```csharp
/* Options:
Version: 1
BaseUrl: http://stackapis.servicestack.net

ServerVersion: 1
MakePartial: True
MakeVirtual: True
MakeDataContractsExtensible: False
AddReturnMarker: True
AddDescriptionAsComments: True
AddDataContractAttributes: False
AddIndexesToDataMembers: False
AddResponseStatus: False
AddImplicitVersion: 
InitializeCollections: True
AddDefaultXmlNamespace: http://schemas.servicestack.net/types
*/
```

### Change Default Server Configuration

The above defaults are also overridable on the ServiceStack Server by modifying the default config on the `NativeTypesFeature` Plugin, e.g:

```csharp
var nativeTypes = this.GetPlugin<NativeTypesFeature>();
nativeTypes.MetadataTypesConfig.MakeVirtual = false;
...
```

We'll go through and cover each of the above options to see how they affect the generated DTO's:

### MakePartial

Adds the `partial` modifier to all types, letting you extend generated DTO's with your own class separate from the generated types:

```csharp
public partial class GetAnswers { ... }
```

### MakeVirtual

Adds the `virtual` modifier to all properties:

```csharp
public partial class GetAnswers {
    ...
    public virtual int QuestionId { get; set; }
}
```

### MakeDataContractsExtensible

Add .NET's DataContract's [ExtensionDataObject](http://msdn.microsoft.com/en-us/library/system.runtime.serialization.extensiondataobject(v=vs.110).aspx) to all DTO's:

```csharp
public partial class GetAnswers
    : IReturn<GetAnswerResponse>, IExtensibleDataObject
{
    ...
    public virtual ExtensionDataObject ExtensionData { get; set; }
}
```

### AddReturnMarker

AddReturnMarker annotates Request DTO's with an `IReturn<TResponse>` marker referencing the Response type ServiceStack infers your Service to return:

```csharp
public class GetAnswers
    : IReturn<GetAnswersResponse> { ... }
``` 

> Original DTO doesn't require a return marker as response type can be inferred from Services return type or when using the `%Response` DTO Naming convention

### AddDescriptionAsComments

Converts any textual Description in `[Description]` attributes as C# Doc comments which allows your API to add intellisense in client projects:

```csharp
///<summary>
///Get a list of Answers for a Question
///</summary>
public class GetAnswers { ... }
```

### AddDataContractAttributes

Decorates all DTO types with `[DataContract]` and properties with `[DataMember]` as well as adding default XML namespaces for all C# namespaces used:

```csharp
[assembly: ContractNamespace("http://schemas.servicestack.net/types", 
           ClrNamespace="StackApis.ServiceModel.Types")]
[assembly: ContractNamespace("http://schemas.servicestack.net/types", 
           ClrNamespace="StackApis.ServiceModel")]
...

[DataContract]
public partial class GetAnswers
{
    [DataMember]
    public virtual int QuestionId { get; set; }
}
```

### AddIndexesToDataMembers

Populates a DataMember Order index for all properties:

```csharp
[DataContract]
public partial class GetAnswers
{
    [DataMember(Order=1)]
    public virtual int QuestionId { get; set; }
}
```

> Requires AddDataContractAttributes=true

### AddResponseStatus

Automatically add a `ResponseStatus` property on all Response DTO's, regardless if it wasn't already defined:

```csharp
public class GetAnswersResponse
{
    ...
    public ResponseStatus ResponseStatus { get; set; }
}
```

### AddImplicitVersion

Lets you specify the Version number to be automatically populated in all Request DTO's sent from the client: 

```csharp
public partial class GetAnswers
    : IReturn<GetAnswersResponse>
{
    public virtual int Version { get; set; }

    public GetAnswers()
    {
        Version = 1;
    }
    ...
}
```

This lets you know what Version of the Service Contract that existing clients are using making it easy to implement ServiceStack's [recommended versioning strategy](http://stackoverflow.com/a/12413091/85785). 

### InitializeCollections

Lets you automatically initialize collections in Request DTO's:

```csharp
public class SearchQuestions
{
    public SearchQuestions()
    {
        Tags = new List<string>{};
    }

    public List<string> Tags { get; set; }
    ...
}
```

Intialized collections lets you take advantage of C#'s collection initializers for a nicer client API:

```csharp
var response = client.Get(new SearchQuestions { 
    Tags = { "redis", "ormlite" }
});
```

### AddDefaultXmlNamespace

This lets you change the default DataContract XML namespace used for all C# namespaces:

```csharp
[assembly: ContractNamespace("http://my.types.net", 
           ClrNamespace="StackApis.ServiceModel.Types")]
[assembly: ContractNamespace("http://my.types.net", 
           ClrNamespace="StackApis.ServiceModel")]
```

> Requires AddDataContractAttributes=true

------

## In Contrast with WCF's Add Service Reference

WCF's **Add Service Reference** also allows generating a typed client from a single url, and whilst it's a great idea, the complexity upon what it's built-on and the friction it imposes were the primary reasons we actively avoided using it (pre-ServiceStack). We instead opted to reuse our server DTO types and created Generic WCF Proxies, to provide a cleaner and simpler solution when consuming our own WCF services. 

### Complexity of WCF's Add Service Reference

To achieve this feature WCF generates its client proxies using a remote services WSDL. A WSDL is basically a machine-readable XML definition language for describing SOAP Services. It's abstract enough to cover different styles of services and introduces a number of artificial concepts to facilitate it, including: Service, Port, Binding, PortType, Operation, Message and Types. As WSDL's are complex they mandate the use of heavy tooling to generate and maintain both the WSDL file, the generated client proxies and its necessary client configuration. Despite all this complexity it's coupled and limited into using the verbose SOAP protocol and XML wire format which when coupled with WCF's promotion of RPC method signatures meant even minor changes would break existing clients, resulting in a heavy and fragile solution for evolving web services.

### How Message based Services would benefit WCF

A small part of a WSDL is the XSD definitions of Types used in the Services. Had WCF only supported a message-based style it could dispense with the overhead of using a WSDL at all and just use XSD schema to generate the DTO's, eliminating the neeed for a SOAP envelope where it could just send [Plain Old XML](http://en.wikipedia.org/wiki/Plain_Old_XML) across the wire. As an added benefit it would've got JSON support for free by reusing the generated types in .NET's JSON DataContract Serializer. 

### Unnecessary Complexity of XSDs

Despite being much simper, even XSD's by themselves are more complex than it needs to be. The XML Schema specification is itself several hundred pages long and contains many elements which make it a poor programmatic fit for any programming language. E.g. use of XML namespaces and attributes in addition to elements does not naturally map to any language type system and causes unnecessary friction and additional boilerplate to handle this mismatch during serialization. 

This is in stark contrast with the JSON spec which [fits on a single page](http://www.json.org/) yet manages to include most of the core elements required for data interchange consisting of `Arrays`, `Objects` and primitive `number`, `string`, `boolean` and `null` types. It's also a prefect fit for most languages where all valid JSON is always convertible to a valid JavaScript object. When more specialized types are required, you have access to the full power of the host programming language to perform custom conversions, providing a more flexible alternative than otherwise breaking clients requests on minor schema changes. 

## ServiceStack's Native Types Feature

As with any ServiceStack feature one of our primary goals is to [minimize unnecessary complexity](https://github.com/ServiceStack/ServiceStack/wiki/Auto-Query#why-not-complexity) by opting for approaches that yield maximum value and minimal complexity, favoring re-use and simple easy to reason about solutions over opaque heavy black-box tools.

We can already see from the WCF scenario how ServiceStack already benefits from its message-based design, where as it's able to reuse any [Generic Service Client](https://github.com/ServiceStack/ServiceStack/wiki/Clients-overview), only application-specific DTO's ever need to be generated, resulting in a much cleaner, simpler and friction-less solution.

Code-first is another approach that lends itself to simpler solutions, which saves the effort and inertia from adapting to interim schemas/specs, often with impedance mismatches and reduced/abstract functionality. In ServiceStack your code-first DTO's are the master authority where all other features are projected off. 

C# also has great language support for defining POCO Data Models, that's as terse as a DSL but benefits from great IDE support and minimal boilerplate, e.g:

```csharp
[Route("/path")]
public class Request : IReturn<Response>
{
    public int Id { get; set; }
    public string Name { get; set; }
    ...
}
```

Starting from a C# model, whilst naturally a better programatic fit also ends up being richer and more expressive than XSD's which supports additional metadata annotations like Attributes and Interfaces. 