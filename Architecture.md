# CShells Architecture

CShells is a lightweight, modular, extensible architecture for building multi-shell (single-tenant or multi-tenant) applications in ASP.NET Core. A *shell* represents an isolated service container (`IServiceProvider`) configured using one or more *features*. Each feature contains a startup class that adds services to the shell during composition.

CShells supports configuration-driven shell definitions via **appsettings.json**, and its extensible design allows shells and features to be sourced from configuration, a database, a remote service, or fully custom providers.

---

## Core Concepts

### Shell

A **Shell** is an isolated DI container built from:

* A **ShellId**
* A list of **enabled features**
* A dictionary of **shell properties**
* A **ShellContext** (the resulting runtime container)

Each shell owns its own `IServiceProvider` and receives only the services and features explicitly registered for it.

### Feature

A **Feature** represents a module of functionality. It typically contains:

* A unique feature name
* Zero or more dependencies on other features
* One or more startup classes implementing `IShellStartup`
* Optional metadata (category, description, display name)

Features are discovered through attribute scanning or via custom providers.

### Feature Startup

A startup class configures services for a feature:

```csharp
public interface IShellStartup
{
    void ConfigureServices(IServiceCollection services, ShellSettings settings);
}
```

Startup classes are marked with:

```csharp
[ShellFeature("FeatureName", DependsOn = new[] { "Core" })]
```

### Shell Host

`IShellHost` composes shells by:

1. Discovering features
2. Resolving dependencies
3. Building DI containers per shell
4. Caching `ShellContext` for runtime usage

Custom host implementations can override any of these responsibilities.

---

## Class Overview

### `ShellId`

Represents the identity of a shell.

```csharp
public readonly record struct ShellId(string Value);
```

### `ShellSettings`

Represents the configuration of a shell.

```csharp
public sealed class ShellSettings
{
    public ShellId Id { get; }
    public IReadOnlyCollection<string> Features { get; }
    public IReadOnlyDictionary<string, string?> Properties { get; }
}
```

### `ShellContext`

Represents a built shell and its service provider.

```csharp
public sealed class ShellContext
{
    public ShellSettings Settings { get; }
    public IServiceProvider Services { get; }
}
```

### `ShellFeatureAttribute`

Defines a feature.

```csharp
[ShellFeature("Weather", DependsOn = new[] { "Core" })]
public class WeatherFeatureStartup : IShellStartup { ... }
```

### Feature Descriptor

Internally used to track:

* Name
* Dependencies
* Startup classes
* Metadata

### Feature Discovery

Scans assemblies for:

* Types implementing `IShellStartup`
* Each associated `ShellFeatureAttribute`

### Feature Dependency Resolution

* Computes the full feature set for a shell
* Automatically includes dependencies
* Ensures deterministic ordering (topological sort)
* Detects cycles and invalid dependencies

---

## Configuration Via `appsettings.json`

Shells can be configured statically:

```json
{
  "CShells": {
    "Shells": [
      {
        "Id": "Default",
        "Features": [ "Core", "Weather" ],
        "Properties": {
          "ConnectionString": "Server=.;Database=DefaultDb;"
        }
      },
      {
        "Id": "Admin",
        "Features": [ "Core", "Admin" ],
        "Properties": {
          "Theme": "Dark"
        }
      }
    ]
  },

  "Weather": {
    "ApiBaseUrl": "https://api.weather.example",
    "ApiKey": "xyz"
  },

  "Admin": {
    "AllowedRoles": [ "Admin", "SuperUser" ]
  }
}
```

---

## Extensibility

### Custom Shell Providers

Implement:

```csharp
public interface IShellSettingsProvider
{
    Task<IReadOnlyCollection<ShellSettings>> LoadShellSettingsAsync(CancellationToken ct = default);
}
```

Then register:

```csharp
builder.Services.AddSingleton<IShellSettingsProvider, DatabaseShellProvider>();
```

### Custom Feature Providers

Instead of attribute-based discovery, a feature source can implement:

```csharp
public interface IFeatureDescriptorProvider
{
    IEnumerable<FeatureDescriptor> GetFeatureDescriptors();
}
```

This allows:

* Database-defined features
* External plugin packages
* Runtime-defined features
* Multi-assembly app modularization

### Replaceable Shell Host

You can override the default host:

```csharp
builder.Services.AddSingleton<IShellHost, CustomShellHost>();
```

Your implementation can:

* Add caching
* Support live reloads
* Pull features from an API
* Hot-create shells on tenant creation
* Destroy shells dynamically

---

## ASP.NET Core Integration

### Middleware Overview

The CShells middleware:

* Resolves the shell ID using `IShellResolver`
* Obtains the `ShellContext` via `IShellHost`
* Creates a scoped `IServiceProvider` for the request
* Applies it to `HttpContext.RequestServices`

### Shell Resolver

Example: resolve shell from path prefix (`/admin` → Admin).

```csharp
public sealed class PathShellResolver : IShellResolver
{
    public ShellId ResolveShellId(HttpContext httpContext)
    {
        var path = httpContext.Request.Path.Value ?? string.Empty;
        return path.StartsWith("/admin") ? new ShellId("Admin") : new ShellId("Default");
    }
}
```

---

## Example `Program.cs`

```csharp
using CShells;
using CShells.AspNetCore;
using Sample;

var builder = WebApplication.CreateBuilder(args);

// 1. Register shell settings from config
builder.Services.AddCShells(builder.Configuration);

// 2. Add ASP.NET Core integration
builder.Services.AddSingleton<IShellResolver, PathShellResolver>();

var app = builder.Build();

// 3. Enable shell middleware
app.UseCShells();

// 4. Default Shell endpoint
app.MapGet("/", async (ICurrentTimeService clock, WeatherService weather) =>
{
    var summary = await weather.GetWeatherAsync();
    return $"[Default Shell] {clock.Now}: {summary}";
});

// 5. Admin Shell endpoint
app.MapGet("/admin", (ICurrentTimeService clock, IAdminDashboardService admin) =>
{
    return $"[Admin Shell] {clock.Now}: {admin.GetDashboardSummary()}";
});

app.Run();
```

---

## Example Features

### Core

```csharp
[ShellFeature("Core")]
public sealed class CoreFeatureStartup : IShellStartup
{
    public void ConfigureServices(IServiceCollection services, ShellSettings settings)
    {
        services.AddScoped<ICurrentTimeService, CurrentTimeService>();
    }
}
```

### Weather

```csharp
[ShellFeature("Weather", DependsOn = new[] { "Core" })]
public sealed class WeatherFeatureStartup : IShellStartup
{
    private readonly IConfiguration _config;

    public WeatherFeatureStartup(IConfiguration config) => _config = config;

    public void ConfigureServices(IServiceCollection services, ShellSettings settings)
    {
        services.Configure<WeatherOptions>(_config.GetSection("Weather"));
        services.AddHttpClient<IWeatherClient, WeatherClient>();
        services.AddScoped<WeatherService>();
    }
}
```

### Admin

```csharp
[ShellFeature("Admin", DependsOn = new[] { "Core" })]
public sealed class AdminFeatureStartup : IShellStartup
{
    public void ConfigureServices(IServiceCollection services, ShellSettings settings)
    {
        services.AddScoped<IAdminDashboardService, AdminDashboardService>();
    }
}
```

---

## Non-HTTP Workloads (Background Tasks)

### Shell Context Scope

```csharp
public interface IShellContextScope : IAsyncDisposable
{
    ShellContext Shell { get; }
    IServiceProvider Services { get; }
}
```

### Example usage in background worker

```csharp
public sealed class MyWorker : BackgroundService
{
    private readonly IShellContextScopeFactory _scopeFactory;

    public MyWorker(IShellContextScopeFactory scopeFactory)
        => _scopeFactory = scopeFactory;

    protected override async Task ExecuteAsync(CancellationToken stoppingToken)
    {
        await using var scope = await _scopeFactory.EnterAsync(new ShellId("Default"), stoppingToken);

        var service = scope.Services.GetRequiredService<MyShellService>();
        await service.RunAsync(stoppingToken);
    }
}
```

---

## Summary

CShells provides:

* Strong DI isolation per shell
* Modular features with dependencies
* Configuration-driven shell definitions
* Replaceable providers for shells, features, host, and resolvers
* ASP.NET Core middleware integration
* Support for both HTTP and non-HTTP workloads

Its architecture is intentionally small but powerful, allowing applications to scale from simple modular monoliths to large multi-tenant systems.

---
