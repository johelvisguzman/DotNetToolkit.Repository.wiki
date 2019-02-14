The DotNetToolkit.Repository supports the ability to execute raw SQL queries.

# Execute Sql Query

```csharp
var repo = new Repository<Customer>();

// The ExecuteSqlQuery is able to take in a function parameter for mapping a data reader into the new entity object
var entitiesInDb = repo.ExecuteSqlQuery(@"
    SELECT
        [C].[Id] AS [Id],
        [C].[Name] AS [Name]
    FROM [dbo].[Customers] AS [C]",
    reader => new Customer {
        Id = reader.GetInt32(0),
        Name = reader.GetString(1)
    }
);
```

# Execute Sql Command

```csharp
var repo = new Repository<Customer>();

// The ExecuteSqlCommand is able to return the number of rows that were updated by the executed sql query
var numOfRowsUpdated = repo.ExecuteSqlQuery(@"
    DELETE FROM [dbo].[Customers] AS [C]
    WHERE [C].[Id] = 1"
);
```