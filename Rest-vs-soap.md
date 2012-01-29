## Rest only

```csharp
//Request DTO
public class Customers
{
}

public class CustomersService : RestServiceBase<Customers>
{
    //Get customers
    public override OnGet(Customers request) {...}
    
    //Add customer
    public override OnPost(Customers request) {...}
    
    //Update customer
    public override OnPut(Customers request) {...}
    
    //Delete customer
    public override OnDelete(Customers request) {...}
}
```

```csharp
Routes.Add<Customers>("/customers")
    .Add<Customers>("/customers/{Id}");
```

## Soap + Rest

```csharp
GetCustomersServiceBase : ServiceBase<GetCustomers> {
   object Run(GetCustomers request){...}
}
AddCustomerServiceBase : ServiceBase<AddCustomer>  {
   object Run(AddCustomer request){...}
}
UpdateCustomerServiceBase : ServiceBase<UpdateCustomer> {
   object Run(UpdateCustomer request){...}
}
DeleteCustomerServiceBase : ServiceBase<DeleteCustomer> {
   object Run( DeleteCustomer  request){...}
}
```

```csharp
Routes.Add<GetCustomers>("/customers")
  .Add<GetCustomers>("/customers/{Id}")
  .Add<AddCustomer>("/customers")
  .Add<UpdateCustomer>("/customers/{Id}")
  .Add<DeleteCustomer>("/customers/{Id}");
```