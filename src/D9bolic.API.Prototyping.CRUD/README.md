# D9bolic.API.Prototyping.CRUD

[![Build & Pack](https://github.com/D9bolic/D9bolic.Api.Prototyping/actions/workflows/build.yml/badge.svg)](https://github.com/D9bolic/D9bolic.Api.Prototyping/actions/workflows/build.yml)

Roslyn source generator that scaffolds CRUD APIs (entities, repositories, controllers and
clients) from a declarative model definition. Put `[Table]` on an entity class and get
repository, service, controller, DbContext factory and DI wiring generated for you.

## Installation

```xml
<PackageReference Include="D9bolic.API.Prototyping.CRUD" Version="0.0.2" OutputItemType="Analyzer" ReferenceOutputAssembly="false" />
```

## Quick start

```csharp
[Table]
public class Product
{
    public int Id { get; set; }
    public string Name { get; set; }
}
```

On build the generator emits, per entity: a repository (over `GenericSqlRepository<>`), a
service interface + implementation, a controller, a DbContext factory, and an extension
method that wires everything up:

```csharp
services.AddGeneratedCRUD(options => options.UseSqlServer(connectionString));
```

That call registers the `DbContext`, ambient `DbContextScope` infrastructure and all
generated repositories/services — no manual DI list to maintain.

Part of the [D9bolic](https://github.com/D9bolic) suite. MIT licensed.