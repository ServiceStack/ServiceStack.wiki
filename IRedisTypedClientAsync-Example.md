This took me about 30 minutes to figure out.
How to create a IRedisTypedClientAsync<T>.
The over-use of "var" makes finding samples very difficult.


    using ServiceStack.Redis; 
    using ServiceStack.Redis.Generic;

    IRedisClientsManager manager = new RedisManagerPool("localhost:6379");
    //IRedisClientAsync rca = manager.GetClientAsync().Result;
    IRedisClientAsync rca = await manager.GetClientAsync();
    IRedisTypedClientAsync<MyPocoObject> typedClientAsync = rca.As<MyPocoObject>();
