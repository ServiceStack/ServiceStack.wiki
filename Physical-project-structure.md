Ideally the root-level **AppHost** project should be kept lightweight and implementation-free. Although for small projects with only a few services it's ok for everything to be in a single project and to simply grow your architecture when and as needed. 

For medium-to-large projects we recommend the physical structure below which we'll model using [this concrete Events example](http://stackoverflow.com/a/15235822/85785) to describe how we'd typically layout a ServiceStack project. For the purposes of this illustration we'll assume our Application is called **EventMan**. 

The order of the projects also show its dependencies, e.g. the top-level `EventMan` project references **all** sub projects whilst the last `EventMan.ServiceModel` project references **none**:

    - EventMan
        AppHost.cs                  //The Service AppHost in an ASP.NET Web or Console App Host project

    - EventMan.ServiceInterface     //All ServiceStack Service implementations (like MVC Controllers)
        EventsService.cs
        EventsReviewsService.cs

    - EventMan.Logic                //Only for larger projects, keeping pure C# logic deps, data models, etc
        IGoogleCalendarGateway      //Example of a external dependency this project could use

    - EventMan.ServiceModel         //Your Service DTOs
        Events.cs                   //Events, CreateEvent, GetEvent, UpdateEvent Request/Response DTOs 
        EventReviews.cs             //EventReviews, GetEventReview, CreateEventReview Request/Response DTOs
        types/
          Event.cs                  //Event type
          EventReview.cs            //EventReview type

With the `EventMan.ServiceModel` DTO's kept in its own separate implementation and dependency-free dll, we're freely able to share this dll on the .NET client project as-is - providing an end-to-end typed API without any code-gen.