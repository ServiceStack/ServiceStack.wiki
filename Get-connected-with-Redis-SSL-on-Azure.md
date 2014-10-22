In ServiceStack 4.0.33 there has been support added for Redis SSL connections. Even though Redis is a back-end system not usually exposed to the wider internet, using SSL where it's available is good practice. Azure Redis offers SSL connects as standard and Redis instance can be created and connected with [ServiceStack.Redis](https://github.com/ServiceStack/ServiceStack.Redis) very quickly.

## Getting ready
First we are going to need a Redis instance to connect to, for this example we will be using Azure, so you will need an active account which you can create at the [Azure home page](https://azure.microsoft.com/).

Once you have access to the [Azure portal](https://portal.azure.com/), we can create a new Redis instance by very simply in 3 steps.

1.Click `New` at the bottom left of the portal.

![New](https://github.com/ServiceStack/Assets/raw/master/img/wikis/redis/azure-new-button.png)

2.Select Redis Cache from the list.

![Redis instance menu item](https://github.com/ServiceStack/Assets/raw/master/img/wikis/redis/azure-create-redis.png)

3.Specify a DNS name, size, resource group and location.

![Create instance](https://github.com/ServiceStack/Assets/raw/master/img/wikis/redis/azure-create-redis-demo.png)

It may take a while for the Redis Cache instance to be ready to use, from experience with a 1GB Basic instance, it takes around 15+ minutes.

Once the instance is ready, we can grab the **password** generated for us from the **Keys tile**. If we copy the key, and store it somewhere our host can access it, we can start connecting to Redis.

![Created Redis Instance and Keys menu](https://github.com/ServiceStack/Assets/raw/master/img/wikis/redis/azure-redis-instance.png)

## Configuring our AppHost
We have all the require information and our Redis Cache instance is running, we can now configure our AppHost to use it! 

To make it simple to use the [IRedisClient](https://github.com/ServiceStack/ServiceStack/blob/master/src/ServiceStack.Interfaces/Redis/IRedisClient.cs) from our web service methods, we can register an `IRedisClientsManager` to handle the clients for us. This way, we can use the `Redis` property from the base class of our services to perform actions on the Redis instance. 

```
public override void Configure(Container container)
{
    var connectionString = AppSettings.GetString("AzureRedisConnectionString");
    var pool = new PooledRedisClientManager(connectionString);
    container.Register<IRedisClientsManager>(pool);
}
```

We are getting our Redis connection string from our AppSettings. The Redis connection string is made up of the domain name of the instance parsing query string parameters to specify other configuration options. For example, `{AzureRedisKey}@servicestackdemo.redis.cache.windows.net?ssl=true` is the value of the connection string in this example.

## Accessing Redis from a web service
Let's look at a simple example that can show our instance is working. We have a "Todo" service that persists items to our Redis instance.

```
// Create your ServiceStack rest-ful web service implementation. 
public class TodoService : Service
{
    public object Get(Todo todo)
    {
        //Return a single Todo if the id is provided.
        if (todo.Id != default(long))
            return Redis.As<Todo>().GetById(todo.Id);

        //Return all Todos items.
        return Redis.As<Todo>().GetAll();
    }

    // Handles creating and updating the Todo items.
    public Todo Post(Todo todo)
    {
        var redis = Redis.As<Todo>();

        //Get next id for new todo
        if (todo.Id == default(long))
            todo.Id = redis.GetNextSequence();

        redis.Store(todo);

        return todo;
    }

    // Handles creating and updating the Todo items.
    public Todo Put(Todo todo)
    {
        return Post(todo);
    }

    // Handles Deleting the Todo item
    public void Delete(Todo todo)
    {
        Redis.As<Todo>().DeleteById(todo.Id);
    }
}

[Route("/todo")]
[Route("/todo/{Id}")]
public class Todo
{
    public long Id { get; set; }
    public string Content { get; set; }
    public int Order { get; set; }
    public bool Done { get; set; }
}
```

Another property that is automatically wired up by registering our PooledRedisClientManager is the `Cache` property which gives us an easy way to handle caching using `[Request.ToOptimizedResultUsingCache](https://github.com/ServiceStack/ServiceStack/wiki/Caching#cache-a-response-of-a-service)`. The snippet below is from the [Northwind example](https://github.com/ServiceStackApps/Northwind).

```
public object Get(CachedCustomers request)
{
    return base.Request.ToOptimizedResultUsingCache(this.Cache, 
        "urn:customers", () =>
            this.ResolveService<CustomersService>()
            .Get(new Customers()));
}
```

