ServiceStack is fortunate to have a vibrant community which quickly saw the value in the capabilities enabled by the [[Service Gateway]] where there already exists a number of own well-documented and supported value-added OSS solutions:

### [ServiceStack.Discovery.Consul](https://github.com/MacLeanElectrical/servicestack-discovery-consul)

The [ConsulFeature](https://github.com/MacLeanElectrical/servicestack-discovery-consul) plugin 
by [Scott Mackay](https://github.com/wwwlicious) leverages the hardened distributed Discovery Services and 
highly available features in [consul.io](https://www.consul.io/) to provide automatic registration and 
de-registration of ServiceStack Services on AppHost **StartUp** and **Dispose** that's available from:

    PM> Install-Package ServiceStack.Discovery.Consul

Without any additional effort beyond registering the `ConsulFeature` plugin and starting a new ServiceStack 
Instance it provides an auto-updating, self-maintaining and periodically checked registry of available Services:

```csharp
public override void Configure(Container container)
{
    SetConfig(new HostConfig {
        WebHostUrl = "http://api.acme.com:1234", // Externally resolvable BaseUrl
    });

    Plugins.Add(new ConsulFeature()); // Register the plugin, that's it!
}
```

![](https://raw.githubusercontent.com/ServiceStack/Assets/master/img/release-notes/ServiceRegistration.png)

Once registered, the Service Gateway works as you'd expect where internal requests are executed in process
and external requests queries the Consul registry to discover the appropriate and available Service to call:

```csharp
public class MyService : Service
{
    public void Any(RequestDTO dto)
    {
        // Gateway will automatically route external requests to correct service
        var internalCall = Gateway.Send(new InternalDTO { ... });
        var externalCall = Gateway.Send(new ExternalDTO { ... });
    }
}
```

![RequestDTO Service Discovery](https://raw.githubusercontent.com/MacLeanElectrical/servicestack-discovery-consul/master/assets/RequestDTOServiceDiscovery.png)

### [ServiceStack.Discovery.Redis](https://github.com/rsafier/ServiceStack.Discovery.Redis)

The [RedisServiceDiscoveryFeature](https://github.com/rsafier/ServiceStack.Discovery.Redis) by
[Richard Safier](https://github.com/rsafier) has similar goals to provide transparent service discovery 
but only requires access to Redis-backed datastore, but is otherwise just as easy to install:

    PM> Install-Package ServiceStack.Discovery.Redis

and Configure:

```csharp
public override void Configure(Container container)
{
    container.Register<IRedisClientsManager>(c => new RedisManagerPool(...));
        
    SetConfig(new HostConfig {
        WebHostUrl = "http://api.acme.com:1234"
    });

    Plugins.Add(new RedisServiceDiscoveryFeature());
}
```

Once registered, calling the same Gateway API's function the same way with internal requests executed
internally and external requests sent to the appropriate available node:

```csharp
public class MyService : Service
{
    public void Any(RequestDTO dto)
    {
        var internalCall = Gateway.Send(new InternalDTO { ... });
        var externalCall = Gateway.Send(new ExternalDTO { ... });

        try 
        {
            var unknown = Gateway.Send(new ExternalDTOWithNoActiveNodesOnline());
        }
        catch(RedisServiceDiscoveryGatewayException e) 
        {
           // If a DTO type is not local or resolvable by Redis discovery process 
           // a RedisServiceDiscoveryGatewayException will be thrown
        }
    }
}
```

Since all Redis Discovery data is stored in a redis instance the state of all available nodes can be viewed 
with any Redis GUI:

![](https://raw.githubusercontent.com/ServiceStack/Assets/master/img/release-notes/RedisDiscoveryScreenshot.png)

#### [ServiceStack.SimpleCloudControl](https://github.com/rsafier/ServiceStack.SimpleCloudControl)

In addition to this Redis Discovery Service Richard is also developing a series of ServiceStack plugins 
that enhances the functionality of ServiceStack.Discovery.Redis and provides cluster awareness to 
additional aspects of a ServiceStack AppHost's internal state.

### Designing for Microservices

Whether or not Systems 
[benefit overall from a fine-grained microservices architecture](http://blog.cleancoder.com/uncle-bob/2014/09/19/MicroServicesAndJars.html),
enough to justify the additional latency, management and infrastructure overhead it requires, we still see 
value in the development process of
[designing for Microservices](https://channel9.msdn.com/events/Build/2016/C918) where decoupling naturally 
isolated components into loosely-coupled subsystems has software-architecture benefits with overall complexity 
of an entire system being reduced into smaller, more manageable logical scopes which encapsulates their capabilities 
[behind small, re-usable, well-defined facades](http://stackoverflow.com/a/32940275/85785).

The ServiceGateway and its Services Discovery ecosystem together with ServiceStack's recommended use of 
impl-free reusable POCO DTO's and its ability to 
[modularize Service implementations across multiple projects](https://github.com/ServiceStack/ServiceStack/wiki/Modularizing-services)
naturally promote a microservices-ready architecture where Service interactions are loosely-coupled behind 
well-defined, reusable, coarse-grained messages. Designing systems in this way later allows the isolated
Service Implementation .dll to be extracted from the main System and wrapped into its own AppHost. Together 
with an agreed Service Discovery solution, allows you to spawn multiple instances of the new Service -
letting you scale, deploy and maintain it independently from the rest of the system.