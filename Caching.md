The DotNetToolkit.Repository also supports the ability for caching queries within the repositories by allowing the use of caching providers.

Currently, the following caching providers are supported by the DotNetToolkit.Repository:

# Microsoft Memory Caching
The [DotNetToolkit.Repository.Extensions.Microsoft.Caching.Memory](/johelvisguzman/DotNetToolkit.Repository/tree/master/src/DotNetToolkit.Repository.Extensions.Microsoft.Caching.Memory) provides an in-memory caching provider for the repositories.

```csharp
var options = new RepositoryOptionsBuilder()
     .UseCachingProvider(new InMemoryCacheProvider())
     .Options;
```