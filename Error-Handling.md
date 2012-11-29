ServiceStack provides flexible way to intercept exceptions. If you need a single entry point for all service exceptions, you can subscribe to `AppHostBase.ServiceExceptionHandler` events in `Configure` method like shown below:

```csharp
    public override void Configure(Container container)
    {
        ServiceExceptionHandler += (request, exception) => {
            //log your exceptions here

            //call default exception handler or prepare your own custom response
            return DtoUtils.HandleException(this, request, exception);
        };
    }
```