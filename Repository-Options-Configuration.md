The repositories can be configured using the [RepositoryOptions](https://github.com/johelvisguzman/DotNetToolkit.Repository/blob/master/src/DotNetToolkit.Repository/Configuration/Options/IRepositoryOptions.cs) object, which can use ORM frameworks like Entity Framework.
The [RepositoryOptions](https://github.com/johelvisguzman/DotNetToolkit.Repository/blob/master/src/DotNetToolkit.Repository/Configuration/Options/IRepositoryOptions.cs) object is built using the [RepositoryOptionsBuilder](https://github.com/johelvisguzman/DotNetToolkit.Repository/blob/master/src/DotNetToolkit.Repository/Configuration/Options/RepositoryOptionsBuilder.cs). 

Currently the following are supported:

* [DotNetToolkit.Repository.EntityFramework](https://github.com/johelvisguzman/DotNetToolkit.Repository/tree/master/src/DotNetToolkit.Repository.EntityFramework)
* [DotNetToolkit.Repository.EntityFrameworkCore](https://github.com/johelvisguzman/DotNetToolkit.Repository/tree/master/src/DotNetToolkit.Repository.EntityFrameworkCore)
* [DotNetToolkit.Repository.AdoNet](https://github.com/johelvisguzman/DotNetToolkit.Repository/tree/master/src/DotNetToolkit.Repository.AdoNet)
* [DotNetToolkit.Repository.NHibernate](https://github.com/johelvisguzman/DotNetToolkit.Repository/tree/master/src/DotNetToolkit.Repository.NHibernate)
* [DotNetToolkit.Repository.AzureStorageBlob](/johelvisguzman/DotNetToolkit.Repository/tree/master/src/DotNetToolkit.Repository.AzureStorageBlob)
* [DotNetToolkit.Repository.AzureStorageTable](/johelvisguzman/DotNetToolkit.Repository/tree/master/src/DotNetToolkit.Repository.AzureStorageTable)
* [DotNetToolkit.Repository.InMemory](https://github.com/johelvisguzman/DotNetToolkit.Repository/tree/master/src/DotNetToolkit.Repository.InMemory)
* [DotNetToolkit.Repository.Json](/johelvisguzman/DotNetToolkit.Repository/tree/master/src/DotNetToolkit.Repository.Json)
* [DotNetToolkit.Repository.Xml](/johelvisguzman/DotNetToolkit.Repository/tree/master/src/DotNetToolkit.Repository.Xml)

Activity within a repository can be intercepted by registering an interceptor (This would be helpful if we need to update an object timestamp before adding it to the database or something)

```csharp
var options = new RepositoryOptionsBuilder()
    .UseInterceptor(new AuditRepositoryInterceptor())
    .Options;
```

```csharp
namespace ExampleApplicationDemo
{
    using DotNetToolkit.Repository.Configuration.Interceptors;
    using System;

    public class AuditRepositoryInterceptor : RepositoryInterceptorBase
    {
        private readonly string _user;

        public AuditRepositoryInterceptor(string loggedInUser)
        {
            _user = loggedInUser;
        }

        public override void AddExecuting<TEntity>(TEntity entity)
        {
            if (entity is IHaveTimeStamp haveStamp)
            {
                var currentTime = DateTime.UtcNow;

                haveStamp.CreateTime = currentTime;
                haveStamp.CreateUser = _user;
                haveStamp.ModTime = currentTime;
                haveStamp.ModUser = _user;
            }
        }

        public override void UpdateExecuting<TEntity>(TEntity entity)
        {
            if (entity is IHaveTimeStamp haveStamp)
            {
                var currentTime = DateTime.UtcNow;

                haveStamp.ModTime = currentTime;
                haveStamp.ModUser = _user;
            }
        }
    }
}
```

We can even register a logger provider which will output any logging being done in the repositories (this will include logging any raw SQL query string being executed if supported by the context provider)

```csharp
var options = new RepositoryOptionsBuilder()
    .UseLoggerProvider(new ConsoleLoggerProvider())
    .Options;
```

We can register a caching provider which allows for caching all query results within the repositories. For more, please check out the [Caching](https://github.com/johelvisguzman/DotNetToolkit.Repository/wiki/Caching) section to see all caching providers that are included.

```csharp
var options = new RepositoryOptionsBuilder()
    .UseCachingProvider(new InMemoryCacheProvider())
    .Options;
```

We can register a mapping provider which takes in a data reader object that is returned by an executed SQL query, and maps it into a new entity form. For more, please check out the [Execute Raw Sql Queries](https://github.com/johelvisguzman/DotNetToolkit.Repository/wiki/Execute-Raw-Sql-Queries) guide.

```csharp
var options = new RepositoryOptionsBuilder()
    .UseMapperProvider(new MapperProvider())
    .Options;
```

We can also configure the repositories from a configuration file. For more configuration details, please check out the [Config File Setup](https://github.com/johelvisguzman/DotNetToolkit.Repository/wiki/Config-File-Setup) guide.

```csharp
var options = new RepositoryOptionsBuilder()
    .UseConfiguration()
    .Options;
```