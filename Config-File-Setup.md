If you wish to use the configuration files to configure the repositories, please follow these steps:

# Element Definitions

Element | Description |
--------- | ------------ |
defaultContextFactory | A typed element that defines the default repository context factory to use |
interceptors | Accepts a collection of typed interceptor elements |
interceptor | A typed element that defines an interceptor which can intercept activity within the repository |
loggingProvider | A typed element that defines a logging provider for logging activity within the repository |
mappingProvider | A typed element that defines a mapping provider for mapping entities when a raw SQL query is executed |
cachingProvider | A typed element that defines a caching provider for caching query results within the repository |

Each element can accept a collection of parameters which can be used to construct the type.

Element | Description |
--------- | ------------ |
parameters | Accepts a collection of parameter elements |
parameter | A name value element |

# Configuration File Template Example for NET451 & NETSTANDARD2

**App.config**
In order for the repositories to read data from the App.config the user will need to add a custom section handler and a configuration section:

```xml
<?xml version="1.0" encoding="utf-8" ?>
<configuration>
  <configSections>
    <!-- For more information on Entity Framework configuration, visit http://go.microsoft.com/fwlink/?LinkID=237468 -->
    <section name="repository" type="DotNetToolkit.Repository.Internal.ConfigFile.ConfigurationSection, DotNetToolkit.Repository" />
  </configSections>
  <repository>
    <defaultContextFactory type="DotNetToolkit.Repository.InMemory.Internal.InMemoryRepositoryContextFactory, DotNetToolkit.Repository.InMemory">
      <parameters>
        <parameter name="ignoreTransactionWarning" value="True" />
        <parameter name="databaseName" value="__InMemoryDatabaseName__" />
      </parameters>
    </defaultContextFactory>
    <loggingProvider type="DotNetToolkit.Repository.Configuration.Logging.ConsoleLoggerProvider, DotNetToolkit.Repository">
      <parameters>
        <parameter name="minLogLevel" value="Debug" />
      </parameters>
    </loggingProvider>
    <cachingProvider type="DotNetToolkit.Repository.Caching.InMemory.InMemoryCacheProvider, DotNetToolkit.Repository.Caching.InMemory">
      <parameters>
        <parameter name="expiry" value="00:00:30" />
      </parameters>
    </cachingProvider>
    <mappingProvider type="DotNetToolkit.Repository.Configuration.Mapper.MapperProvider, DotNetToolkit.Repository" />
    <interceptors>
      <interceptor type="ExampleApplication.TestRepositoryInterceptor, ExampleApplication">
        <parameters>
          <parameter name="randomParameter" value="random parameter value"/>
        </parameters>
      </interceptor>
    </interceptors>
  </repository>
</configuration>
```

```csharp
var options = new RepositoryOptionsBuilder()
    .UseConfiguration() // it will use the App.config file
    .UseConfiguration(fileName) // it will use an arbitrary file path to load the xml file
    .Options;
```

# Configuration File Template Example for NET451, NETSTANDARD1.3 & NETSTANDARD2

**appsettings.config**
In order for the repositories to read data from the appsettings.json file the user will need to add a section to the file:

```json
{
  "repository": {
    "defaultContextFactory": {
      "type": "DotNetToolkit.Repository.InMemory.Internal.InMemoryRepositoryContextFactory, DotNetToolkit.Repository.InMemory",
      "parameters": {
        "ignoreTransactionWarning": true,
        "databaseName": "__InMemoryDatabaseName__"
      }
    },
    "loggingProvider": {
      "type": "DotNetToolkit.Repository.Configuration.Logging.ConsoleLoggerProvider, DotNetToolkit.Repository",
      "parameters": {
        "minLogLevel": "Debug"
      }
    },
    "cachingProvider": {
      "type": "DotNetToolkit.Repository.Caching.InMemory.InMemoryCacheProvider, DotNetToolkit.Repository.Caching.InMemory",
      "parameters": {
        "expiry": "00:00:30"
      }
    },
    "mappingProvider": {
      "type": "DotNetToolkit.Repository.Configuration.Mapper.MapperProvider, DotNetToolkit.Repository"
    },
    "interceptors": [
      {
        "type": "DotNetToolkit.Repository.Integration.Test.Data.TestRepositoryInterceptor, DotNetToolkit.Repository.Integration.Test",
        "parameters": {
          "randomParameter": "random param value",
        }
      }
    ]
  }
}
```

```csharp
var options = new RepositoryOptionsBuilder()
    .UseConfiguration(Microsoft.Extensions.Configuration.IConfiguration) // it will use a configuration section
    .Options;
```

Additionally, any element type that is defined in the configuration file can be resolved by using the 
[RepositoryDependencyResolver](https://github.com/johelvisguzman/DotNetToolkit.Repository/tree/master/src/DotNetToolkit.Repository/RepositoryDependencyResolver.cs).