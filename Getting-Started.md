To get started with DotNetToolkit.Repository, please follow these steps.

# Installation

This will install an in-memory database for the repositories to use.

```
PM> Install-Package DotNetToolkit.Repository.InMemory
```

# How to use

First, we need to define an entity type which will be managed by the repository.

```csharp
namespace MyApplicationDemo
{
    public class Customer
    {
	public int Id { get; set; }
        public string Name { get; set; }
    }
}
```

Create a [RepositoryOptions](https://github.com/johelvisguzman/DotNetToolkit.Repository/blob/master/src/DotNetToolkit.Repository/Configuration/Options/IRepositoryOptions.cs) object with a registered ORM provider to be used (in this example we will be using the [in-memory database](https://github.com/johelvisguzman/DotNetToolkit.Repository/tree/master/src/DotNetToolkit.Repository.InMemory)). The [RepositoryOptions](https://github.com/johelvisguzman/DotNetToolkit.Repository/blob/master/src/DotNetToolkit.Repository/Configuration/Options/IRepositoryOptions.cs) object is built using the [RepositoryOptionsBuilder](https://github.com/johelvisguzman/DotNetToolkit.Repository/blob/master/src/DotNetToolkit.Repository/Configuration/Options/RepositoryOptionsBuilder.cs). For more configuration details, please check out the [Configuration](https://github.com/johelvisguzman/DotNetToolkit.Repository/wiki/Repository-Options-Configuration) guide.

Additionally, the repositories can also be configured using the [RepositoryDependencyResolver](https://github.com/johelvisguzman/DotNetToolkit.Repository/tree/master/src/DotNetToolkit.Repository/RepositoryDependencyResolver.cs) to use an IOC container.

```csharp
using DotNetToolkit.Repository;
using DotNetToolkit.Repository.Configuration.Options;
using DotNetToolkit.Repository.InMemory;

namespace MyApplicationDemo
{
    class Program
    {
        static void Main(string[] args)
        {
            // **** Configure Repository ****
	    
            var options = new RepositoryOptionsBuilder()
                .UseInMemoryDatabase()
                .Options;

            // **** Create the repository for a Customer entity ****

            var repo = new Repository<Customer>(options);
        }
    }
}
```

Now we can start using the functionality from the repository to create, update, delete, and find entities.

```csharp
using DotNetToolkit.Repository;
using DotNetToolkit.Repository.Configuration.Options;
using DotNetToolkit.Repository.InMemory;

namespace MyApplicationDemo
{
    class Program
    {
        static void Main(string[] args)
        {
            // **** Configure Repository ****
	    
            var options = new RepositoryOptionsBuilder()
                .UseInMemoryDatabase()
                .Options;

            // **** Create the repository for a Customer entity ****

            var repo = new Repository<Customer>(options);
			
            // **** Create Items **** 

            var customer = new Customer() { Id = 1, Name = "Random Name" }
			
            repo.Add(customer);

            // **** Find Items **** 
            
           var customerInDb = repo.Find(c=> c.Name.Equals("Random Name"));
			
            // **** Update Items **** 

            customerInDb.Name = "New Random Name";
			
            repo.Update(customerInDb);
			
            // **** Delete Items **** 
            
            repo.Delete(customerInDb);
        }
    }
}
```
Please checkout the following guide on how to apply filtering, pagination, and even sorting using [query options](https://github.com/johelvisguzman/DotNetToolkit.Repository/wiki/Query-Options-&-Results).