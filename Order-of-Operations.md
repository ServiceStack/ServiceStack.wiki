## Custom event hooks

This list shows the order in which any user-defined custom hooks are executed:

  1. `EndointHostConfig.RawHttpHandlers` are executed before anything else, i.e. returning any ASP.NET `IHttpHandler` by-passes ServiceStack completely and processes your custom `IHttpHandler` instead.
  2. The `IAppHost.PreRequestFilters` gets executed before the Request DTO is deserialized
  3. Default Request DTO Binding or [Custom Request Binding][4] _(if registered)_
  4. [Request Filter Attributes][3] with **Priority < 0** gets executed
  5. Then any [Global Request Filters][1] get executed
  6. Followed by [Request Filter Attributes][3] with **Priority >= 0**
  7. Action Request Filters _(New API only)_
  8. Then your **Service is executed**
  9. Action Response Filters _(New API only)_
  10. Followed by [Response Filter Attributes][3] with **Priority < 0** 
  11. Then [Global Response Filters][1] 
  12. Followed by [Response Filter Attributes][3] with **Priority >= 0** 

Any time you close the Response in any of your filters, i.e. `httpRes.Close()` the processing of the response is short-circuited and no further processing is done on that request.

## Implementation architecture diagram

The [Implementation architecture diagram][2] shows a visual cue of the internal order of operations that happens in ServiceStack:

![ServiceStack Overview](http://www.servicestack.net/files/servicestack-overview-01.png)

After the IHttpHandler is returned, it gets executed with the current ASP.NET or HttpListener request wrapped in a common [IHttpRequest](https://github.com/ServiceStack/ServiceStack/blob/master/src/ServiceStack.Interfaces/ServiceHost/IHttpRequest.cs) instance. 

The implementation of [RestHandler](https://github.com/ServiceStack/ServiceStack/blob/master/src/ServiceStack/WebHost.Endpoints/RestHandler.cs) shows what happens during a typical ServiceStack request:

![ServiceStack Request Pipeline](http://www.servicestack.net/files/servicestack-overview-02.png)

  [1]: https://github.com/ServiceStack/ServiceStack/wiki/Request-and-response-filters
  [2]: https://github.com/ServiceStack/ServiceStack/wiki/Architecture-overview
  [3]: https://github.com/ServiceStack/ServiceStack/wiki/Filter-attributes
  [4]: https://github.com/ServiceStack/ServiceStack/wiki/Serialization-deserialization