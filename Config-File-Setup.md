If you wish to use the configuration files to configure the repositories, please follow these steps:

# Element Definitions

Element | Description | Attributes
--------- | ------------ | ------------
defaultContextFactory | Defines the default repository context factory to use | type
interceptors | Accepts a collection of interceptor elements |
loggingProvider | Defines a logging provider to use | type
cachingProvider | Defines a caching provider to use | type, expiry
mappingProvider | Defines a mapping provider to use | type

Each element can accept a collection of parameters which can be used to construct the type, or a key value collection as well

Element | Description |
--------- | ------------ |
parameters | Accepts a collection of parameter elements |
keyValues | Accepts a collection of key value elements |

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
      <keyValues>
        <add key="ignoreTransactionWarning" value="True" />
        <add key="databaseName" value="__InMemoryDatabaseName__" />
      </keyValues>
    </defaultContextFactory>
    <loggingProvider type="DotNetToolkit.Repository.Configuration.Logging.ConsoleLoggerProvider, DotNetToolkit.Repository">
      <parameters>
        <parameter value="Debug" type="DotNetToolkit.Repository.Configuration.Logging.LogLevel, DotNetToolkit.Repository" />
      </parameters>
    </loggingProvider>
    <cachingProvider type="DotNetToolkit.Repository.Extensions.Microsoft.Caching.Memory.InMemoryCacheProvider, DotNetToolkit.Repository.Extensions.Microsoft.Caching.Memory">
      <keyValues>
        <add key="expiry" value="00:00:30" />
      </keyValues>
    </cachingProvider>
    <interceptors>
      <interceptor type="DotNetToolkit.Repository.Test.Data.TestRepositoryInterceptor, DotNetToolkit.Repository.Test">
        <parameters>
          <parameter value="random param" />
          <parameter value="True" type="System.Boolean" />
        </parameters>
      </interceptor>
    </interceptors>
  </repository>
</configuration>
```

# Configuration File Template Example for NET451, NETSTANDARD1.3 & NETSTANDARD2

**appsettings.config**
In order for the repositories to read data from the appsettings.json file the user will need to add a section to the file:

```json
{
  "repository": {
    "defaultContextFactory": {
      "type": "DotNetToolkit.Repository.InMemory.Internal.InMemoryRepositoryContextFactory, DotNetToolkit.Repository.InMemory",
      "keyValues": {
        "ignoreTransactionWarning": "True",
        "databaseName": "__InMemoryDatabaseName__"
      }
    },
    "loggingProvider": {
      "type": "DotNetToolkit.Repository.Configuration.Logging.ConsoleLoggerProvider, DotNetToolkit.Repository",
      "parameters": [
        {
          "type": "DotNetToolkit.Repository.Configuration.Logging.LogLevel, DotNetToolkit.Repository",
          "value": "Debug"
        }
      ]
    },
    "cachingProvider": {
      "type": "DotNetToolkit.Repository.Extensions.Microsoft.Caching.Memory.InMemoryCacheProvider, DotNetToolkit.Repository.Extensions.Microsoft.Caching.Memory",
      "keyValues": {
        "expiry": "00:00:30"
      }
    },
    "mappingProvider": {
      "type": "DotNetToolkit.Repository.Configuration.Mapper.MapperProvider, DotNetToolkit.Repository"
    },
    "interceptors": [
      {
        "type": "DotNetToolkit.Repository.Test.Data.TestRepositoryInterceptor, DotNetToolkit.Repository.Test",
        "parameters": [
          {
            "type": "System.String",
            "value": "random param"
          },
          {
            "type": "System.Boolean",
            "value": "True"
          }
        ]
      }
    ]
  }
}
```

Additionally, any element type that is defined in the configuration file can be resolved by using the ConfigurationProvider.SetDefaultFactory.