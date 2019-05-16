The DotNetToolkit.Repository provides dependency injection packages which will register all repositories, interceptors and services automatically. The dependency injection packages contain an extension method for its specified container which will scan for all IRepository<...>, IService<...> and IRepositoryInterceptor implementations in all the executing assemblies, and will register them so that you don't have to.

Currently, the following containers are supported by the DotNetToolkit.Repository:

* [DotNetToolkit.Repository.Extensions.Microsoft.DependencyInjection](/johelvisguzman/DotNetToolkit.Repository/tree/master/src/DotNetToolkit.Repository.Extensions.Microsoft.DependencyInjection)
* [DotNetToolkit.Repository.Extensions.Unity](/johelvisguzman/DotNetToolkit.Repository/tree/master/src/DotNetToolkit.Repository.Extensions.Unity)
* [DotNetToolkit.Repository.Extensions.Ninject](/johelvisguzman/DotNetToolkit.Repository/tree/master/src/DotNetToolkit.Repository.Extensions.Ninject)

Additionally, the repositories can be configured using the [RepositoryDependencyResolver](/johelvisguzman/DotNetToolkit.Repository/tree/master/src/DotNetToolkit.Repository/RepositoryDependencyResolver.cs) to use an IOC container.