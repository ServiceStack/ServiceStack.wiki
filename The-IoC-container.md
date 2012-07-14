ServiceStack uses a slightly modified version of [Funq](http://funq.codeplex.com/) - which was adopted because of its excellent [performance and memory characteristics](http://www.servicestack.net/benchmarks/). ServiceStack's version of Funq has been enhanced with Expression-based Auto-wiring and lifetime Request Scope.

If you so wish, you can still elect to use your favourite IOC by creating an `IContainerAdapter` for them. See below for examples of adapters for popular IOC's. All ServiceStack's customizable hooks support Auto-wiring out-of-the-box, namely:

- [Services](https://github.com/ServiceStack/ServiceStack/wiki/Your-first-webservice-explained)
- [Request and Response Filter attributes](https://github.com/ServiceStack/ServiceStack/wiki/Filter-attributes) _(are executed before a service gets called)_
- [Validators](https://github.com/ServiceStack/ServiceStack/wiki/Validation) _(validates a request DTO before the service gets called)_

For each of these features, dependencies are resolved for all parameters in the largest constructor as well as all public properties.

## Auto-wire Registration

You can register dependencies so that all the dependencies are automatically auto-wired. Just like the hooks above, once resolved Funq will create a new instance resolving dependencies for the largest constructor as well as all public properties.

```csharp
container.RegisterAutoWired<MyType>();
container.RegisterAutoWiredAs<MyType,IMyType>();
```

There's also support for registration of run-time types with these APIs below:

```csharp
container.RegisterAutoWiredType(typeof(MyType));
container.RegisterAutoWiredType(typeof(MyType),typeof(IMyType));
container.RegisterAutoWiredTypes(typeof(MyType),typeof(MyType2),typeof(MyType3));
```

## Custom Registration
Funq also supports custom creation of instances. When used no auto-wiring is performed and it's left up to you to explicitly resolve all your dependencies.

### Using Custom Factories

In addition to Auto-wiring Funq allows you to customize the creation of your instance with custom delegates. This is useful when your dependencies require custom configuration. E.g:

```csharp
container.Register(c => new MyType(c.Resolve<IDependency>(), connectionString));
container.Register<IMyType>(c => new MyType(c.Resolve<IDependency>(), connectionString));
container.Register(c => CreateAndInitialzeMyType(c.Resolve<IDependency1>(), c.Resolve<IDependency2>));
```

### Register instances

Other than factories, you can also register custom instances where instead of returning a lambda above you can 

```csharp
container.Register(new MyType(c.Resolve<IDependency>(), connectionString));
```

> **Note:** When using the methods above, the properties and the constructor of the registered type aren't auto-wired (ie **the properties and the constructor are not injected**). You would need to do that manually like that:
```csharp
container.Register<T>(c => new Foo(c.Resolve<Some>(), c.Resolve<Other>(), c.Resolve<Dependencies>());
```

## Object lifetime

By default all dependencies registered in Funq have singleton scope, where the same instance is injected into all dependencies. This behaviour can be changed by defining the scope explicitly, which is supported with the following APIs:

```csharp
container.Register(c => new MyType()).ReusedWithin(ReuseScope.None); 
container.RegisterAutoWired<MyType>().ReusedWithin(ReuseScope.None); 
container.RegisterAutoWiredAs<MyType,IMyType>().ReusedWithin(ReuseScope.None); 
container.RegisterAutoWiredType(typeof(MyType), ReuseScope.None); 
container.RegisterAutoWiredType(typeof(MyType), typeof(IMyType), ReuseScope.None); 
```

### Supported Lifetime Scopes

- `ReuseScope.Container`: Singleton scope (a instance is used per application lifetime)
- `ReuseScope.Request`: Request scope (a instance is used per request lifetime)
- `ReuseScope.None`: Transient scope (a new instance is created every time)

> **Info:** Funq also supports child containers when `ReuseScope.Hierarchy` is specified, the dependency will also be available in child containers. However, most users will not require this advanced feature. 

## Use another IoC container

```csharp
public interface IContainerAdapter {
    T Resolve<T>();
    T TryResolve<T>();
}
```

#### Example Usage
```csharp
IKernel kernel = new StandardKernel();
container.Adapter = new NinjectIocAdapter(kernel);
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