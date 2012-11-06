From a birds-eye view ServiceStack can return any of:

  - Any DTO object -> serialized to Response ContentType
  - HttpResult, HttpError, CompressedResult (IHttpResult) for Customized HTTP response

### Customizing the HTTP Response  
You have complete control and can customize the HTTP response of your service by decorating it inside a `HttpResult` or `HttpError` object, or by using a [Request Filter Attribute](https://github.com/ServiceStack/ServiceStack/wiki/Filter-attributes) like the built-in `[AddHeader]` or your own e.g:

```csharp
public class HelloService : Service
{ 
    public object Get(Hello request) 
    { 
        var responseDto;
        return new HttpResult(responseDto, HttpStatusCode.Conflict);

        //return or throw HttpError:
        return new HttpError(System.Net.HttpStatusCode.Conflict, "SomeErrorCode");
    }

    [AddHeader(ContentType = "text/plain")]
    public string Get(Hello request)
    {
        return "Hello, {0}!".Fmt(request.Name);
    }
}
```
  
> **Tip:** You can also throw an HttpError everywhere in your code and it will behave the same as returning the http error:
`throw new HttpError(System.Net.HttpStatusCode.Conflict, "SomeErrorCode");`


### Different Return Types
The following types are not converted (to different Content-Types) but get written directly to the Response Stream:

  - `String`
  - `Stream`
  - `IStreamWriter`
  - `byte[]` - with the `application/octet-stream` Content Type.
  
From the [HelloWorld ServiceStack.UseCase](https://github.com/ServiceStack/ServiceStack.UseCases/blob/master/HelloWorld/Global.asax.cs) demo:

```csharp
public class HelloService : Service
{
    public string Get(HelloHtml request)
    {
        return "<h1>Hello, {0}!</h1>".Fmt(request.Name);
    }

    [AddHeader(ContentType = "text/plain")]
    public string Get(HelloText request)
    {
        return "<h1>Hello, {0}!</h1>".Fmt(request.Name);
    }

    [AddHeader(ContentType = "image/png")]
    public Stream Get(HelloImage request)
    {
        var width = request.Width.GetValueOrDefault(640);
        var height = request.Height.GetValueOrDefault(360);
        var bgColor = request.Background != null ? Color.FromName(request.Background) : Color.ForestGreen;
        var fgColor = request.Foreground != null ? Color.FromName(request.Foreground) : Color.White;

        var image = new Bitmap(width, height);
        using (var g = Graphics.FromImage(image))
        {
            g.Clear(bgColor);

            var drawString = "Hello, {0}!".Fmt(request.Name);
            var drawFont = new Font("Times", request.FontSize.GetValueOrDefault(40));
            var drawBrush = new SolidBrush(fgColor);
            var drawRect = new RectangleF(0, 0, width, height);

            var drawFormat = new StringFormat {
                LineAlignment = StringAlignment.Center,
                Alignment = StringAlignment.Center };

            g.DrawString(drawString, drawFont, drawBrush, drawRect, drawFormat);

            var ms = new MemoryStream();
            image.Save(ms, ImageFormat.Png);
            return ms;
        }
    }

    public HelloResponse Get(Hello request)
    {
        return new HelloResponse { Result = "Hello, {0}!".Fmt(request.Name) };

        //C# client can call with:
        //var response = client.Get(new Hello { Name = "ServiceStack" });
    }
}
```

### Details

In addition to returning plain C# objects, ServiceStack allows you to return any **Stream** or IStreamWriter (which is a bit more flexible on how you write to the response stream):

```csharp
    public interface IStreamWriter
    {
        void WriteTo(Stream stream);
    }
```

Both though allow you to write directly to the Response OutputStream without any additional conversion overhead.

If you want to customize the HTTP headers at the sametime you just need to implement [IHasOptions](https://github.com/ServiceStack/ServiceStack/blob/master/src/ServiceStack.Interfaces/ServiceHost/IHasOptions.cs) where any Dictionary Entry is written to the Response HttpHeaders.

```csharp
    public interface IHasOptions
    {
        IDictionary<string, string> Options { get; }
    }
```

Further than that, the IHttpResult allows even finer-grain control of the HTTP output (status code, headers, ...) where you can supply a custom Http Response status code. You can refer to the implementation of the [HttpResult](https://github.com/ServiceStack/ServiceStack/blob/master/src/ServiceStack.Common/Web/HttpResult.cs) object for a real-world implementation of these above interfaces.