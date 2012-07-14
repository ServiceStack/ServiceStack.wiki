ServiceStack uses a slightly modified version of [Funq](http://funq.codeplex.com/) - a very fast IoC container. Funq is also used internally for creating new service instances because of the high performance. Of course there's the possibility
to use another IoC container as a dependency repository where Funq can try to access registered type which were not registered in Funq itself. So you aren't forced to use Funq as your IoC container.

So you can resolve any types from your custom IoC container except of:

- Services
- Filter attributes _(are executed before a service gets called)_
- Validators _(validates a request DTO before the service gets called)_

These are **main components of ServiceStack** which have very high performance requirements, so they need to be heavily cached. You'll read more about filter attributes and validators in the next documentation pages.

### Register factories

Funq has the option to register `Func<TType>` as factories. These functions can be anything which has the correct signature and are not limited to delegates of the form

`c=> new MyType()`

but could be

`c => CreateAndInitialzeMyType(c.Resolve<IOne>(), c.Resolve<ITwo>)`


The first is using the type-safe generic Register methods. There are versions for both named and un-named registrations. Both take as a parameter, a delegate which takes a Container as its single parameter and returns an instance of the type.

```csharp
public IRegistration Register<TType>(Func<Container, TType> func)
public IRegistration Register<TType>(string name, Func<Container, TType>func)
```

### Register instances

The second method is using the type-safe generic register instance methods. There are versions for both named and un-named registrations. Both take as a parameter, an instance of the type.

```csharp
public void Register<TType>(TType instance)
public void Register<TType>(string name, TType instance)
```

> **Note:** When using the methods above, the properties and the constructor of the registered type aren't auto-wired (ie **the properties and the constructor are not injected**). You would need to do that manually like that:
```csharp
container.Register<T>(c => new Foo(c.Resolve<Some>(), c.Resolve<Other>(), c.Resolve<Dependencies>());
```

### Register and auto-wire

```csharp
public IRegistration<T> RegisterAutoWired<T>();
public IRegistration<TAs> RegisterAutoWiredAs<T, TAs>() where T : TAs;
```

If you are using one of these two methods, **the constructor and the properties of the registered type will be injected**, too. 

Funq chooses the constructor with the most parameters to create a new auto-wired instance of an object.
 
## Object lifetime

By default all dependencies registered with Funq are singleton. If you want that a new dependency is created everytime (ie transient scope), you need to define the reuse scope manually:

```csharp
container.Register(c => new TodoRepository()).ReusedWithin(ReuseScope.None);
```

- `ReuseScope.None`: Transient scope (a new instance is created every time)
- `ReuseScope.Request`: Request scope (a instance is used per request lifetime)
- `ReuseScope.Container`: Singleton scope (a instance is used per application lifetime)

> **Info:** Funq has a feature to create child containers. If `ReuseScope.Hierarchy` is specified, the dependency will also be available in child containers. However, most users should be fine without using this advanced feature. 

# Use another IoC container

```
    public interface IContainerAdapter
    {
        T Resolve<T>();
        T TryResolve<T>();
    }
```

If you've registered a dependency repository (ie `IContainerAdapter`), the services itself are created by Funq, but the properties of the services are injected by your custom dependency repository (Windsor, Ninject, ...). So for every property on a service, the method `TryResolve<T>` is called. How the `IContainerAdapter` creates the type of the requested instance doesn't matter. Like for services, it work's the same with filter attributes and validators.

Of course custom attributes (like `[Ignore]` from Ninject which notify the Ninject container to not resolve the marked property) or something similar of your custom IoC container aren't noted in the services, because Funq is the one which creates a service. But for all types which are resolved by calling `IContainerAdapter` the behavior of your IoC container isn't changed. 

So here are some example how to use some popular IoC containers side-by-side with Funq. Of course you aren't limited to the these IoC containers, you can use any IoC container of your choice.

### Use Ninject
```csharp
    public class NinjectIocAdapter : IContainerAdapter
    {
        private readonly IKernel kernel;

        public NinjectIocAdapter(IKernel kernel)
        {
            this.kernel = kernel;
        }

        public T Resolve<T>()
        {
            return this.kernel.Get<T>();
        }

        public T TryResolve<T>()
        {
            return this.kernel.TryGet<T>();
        }
    }
```

Then in the `AppHost` `Configure(Container container)` method you need to enable this adapter:

```csharp
//Create Ninject IoC container
IKernel kernel = new StandardKernel();
//Now register all depedencies to your custom IoC container
//...

//Register Ninject IoC container, so ServiceStack can use it
container.Adapter = new NinjectIocAdapter(kernel);
```

### Use StructureMap

```csharp
public class StructureMapContainerAdapter : IContainerAdapter
{
	public T TryResolve<T>()
	{
		return ObjectFactory.TryGetInstance<T>();
	}

	public T Resolve<T>()
	{
		return ObjectFactory.TryGetInstance<T>();
	}
}
```

In `AppHost` `Configure`:
```csharp
//Configure User Defined REST Paths
container.Adapter = new StructureMapContainerAdapter();

//Register your dependencies
ObjectFactory.Inject(typeof(IFoo), new Foo());
```

> **Note:** Due a behavior of StructureMap, you need your `AppHost` declare as `internal`, eg: 
`internal class AppHost : AppHostBase`

### Use Windsor

```csharp
public class WindsorContainerAdapter : IContainerAdapter, IDisposable 
{ 
    private readonly IWindsorContainer _container; 

    public WindsorContainerAdapter() 
    { 
        _container = new WindsorContainer().Install(FromAssembly.InThisApplication(), 
             FromAssembly.InDirectory(new ApplicationAssemblyFilter())); 
    } 

    public T TryResolve<T>() 
    { 
       if (_container.Kernel.HasComponent(typeof(T)))
       {
          return (T)_container.Resolve(typeof(T));
       }

       return default(T); 
    } 

    public T Resolve<T>() 
    { 
        return _container.Resolve<T>(); 
    } 

    public void Dispose() 
    { 
        _container.Dispose(); 
    } 
} 
```
### Use Autofac
```csharp
public class AutofacIocAdapter : IContainerAdapter
{
    private readonly IContainer _container;

    public AutofacIocAdapter(IContainer container)
    {
        _container = container;
    }

    public T Resolve<T>()
    {
        return _container.Resolve<T>();
    }

    public T TryResolve<T>()
    {
        T result;

        if (_container.TryResolve<T>(out result))
        {
            return result;
        }

        return default(T);
    }
}
```

Then in the `AppHost` `Configure(Container container)` method you need to enable this adapter:

```csharp
//Create Autofac builder
var builder = new ContainerBuilder();
//Now register all depedencies to your custom IoC container
//...

//Register Autofac IoC container adapter, so ServiceStack can use it
IContainerAdapter adapter = new AutofacIocAdapter(builder.Build())
container.Adapter = adapter;
```
	Next wikipage: [Metadata page](https://github.com/ServiceStack/ServiceStack/wiki/Metadata-page)