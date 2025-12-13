# ControllerService

```csharp
public static class ControllerServices
{
    public static IServiceCollection AddControllerServices(this IServiceCollection services)
    {
        services
            .AddControllers()
            .AddJsonOptions(options =>
            {
                options.JsonSerializerOptions.PropertyNamingPolicy = JsonNamingPolicy.CamelCase;
                options.JsonSerializerOptions.WriteIndented = true;
                options.JsonSerializerOptions.Converters.Add(new JsonStringEnumConverter());
            });

        return services;
    }
}
```

# SerializeService для minimalAPI

```Csharp
public static class SerializeServices
{
  public static IServiceCollection AddSerializeServices(this IServiceCollection services)
  {
      services.ConfigureHttpJsonOptions(options =>
      {
          options.SerializerOptions.PropertyNamingPolicy = JsonNamingPolicy.CamelCase;
          options.SerializerOptions.WriteIndented = true;
      });
      
      services.Configure<JsonOptions>(options =>
      {
          options.SerializerOptions.Converters.Add(new JsonStringEnumConverter());
      });
      
      return services;
  }    
}
```

# Настройки сериализации

# Enums

```Csharp
builder.Services.Configure<JsonOptions>(options =>
{
    options.SerializerOptions.Converters.Add(new JsonStringEnumConverter());
});
```

# Newtonsoft

```Csharp

// если происходит цикл при связи 1:M через API
builder.Services.AddControllersWithViews()
    .AddNewtonsoftJson(options =>
    options.SerializerSettings.ReferenceLoopHandling = Newtonsoft.Json.ReferenceLoopHandling.Ignore
);
```

# Option json

```Csharp
builder.Services.AddControllers()
 .AddJsonOptions(options =>
 {
 options.JsonSerializerOptions.WriteIndented = true;
 });
```













