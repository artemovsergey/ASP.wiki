# Package

```xml
  <ItemGroup>
    <PackageReference Include="Swashbuckle.AspNetCore" Version="10.2.3" />
    <PackageReference Include="Swashbuckle.AspNetCore.Annotations" Version="10.2.3" />
  </ItemGroup>
```

# Swagger Services

В Swashbuckle v10 + Microsoft.OpenApi v2.x интерфейсы `IDocumentFilter`, `ISchemaFilter`, `IOperationFilter` **удалены**.  
Типы `OpenApiObject`, `OpenApiString`, `OpenApiInteger`, `IOpenApiAny` — **удалены** из Microsoft.OpenApi v2.x.

```Csharp
public static class SwaggerServices
{
    public static IServiceCollection AddSwaggerServices(this IServiceCollection services)
    {
        services.AddEndpointsApiExplorer();
        services.AddSwaggerGen(c =>
        {
            var xmlFile = $"{Assembly.GetExecutingAssembly().GetName().Name}.xml";
            var xmlPath = Path.Combine(AppContext.BaseDirectory, xmlFile);
            if (File.Exists(xmlPath))
                c.IncludeXmlComments(xmlPath);

            c.SwaggerDoc(
                "v1",
                new OpenApiInfo
                {
                    Title = "My API",
                    Version = "v1",
                    Description = "API description",
                }
            );

            c.AddSecurityDefinition(
                "Bearer",
                new OpenApiSecurityScheme
                {
                    Type = SecuritySchemeType.Http,
                    Scheme = "bearer",
                    BearerFormat = "JWT",
                    Description = "Введите JWT токен. Пример: eyJhbGciOiJIUzI1NiIs...",
                }
            );

            c.AddSecurityRequirement(_ => new OpenApiSecurityRequirement
            {
                { new OpenApiSecuritySchemeReference("Bearer"), [] },
            });
        });

        return services;
    }
}
```

# Enum как string в Swagger

В Microsoft.OpenApi v2.x `IOpenApiSchema` — immutable (read-only).  
Чтобы enum отображались как `string` со списком значений, используйте `JsonStringEnumConverter`:

```Csharp
using System.Text.Json.Serialization;

services.ConfigureHttpJsonOptions(options =>
{
    options.SerializerOptions.Converters.Add(new JsonStringEnumConverter());
});
services.AddControllers().AddJsonOptions(options =>
{
    options.JsonSerializerOptions.Converters.Add(new JsonStringEnumConverter());
});
```

Swagger автоматически подхватит enum из JSON-сериализации.

# ErrorResponse примеры

```Csharp
// Вместо OperationFilter используйте примеры в SwaggerExamples/
public class ErrorResponseExample : IExamplesProvider<ErrorResponse>
{
    public ErrorResponse GetExamples()
    {
        return new ErrorResponse
        {
            StatusCode = "400",
            Message = "Invalid request",
            Detail = "Параметры запроса невалидны"
        };
    }
}
```

# Swagger Middleware

```csharp
public static class SwaggerMiddleware
{
    public static WebApplication UseSwaggerMiddleware(this WebApplication app)
    {
        app.UseSwagger();
        app.UseSwaggerUI(c =>
        {
            c.SwaggerEndpoint("/swagger/v1/swagger.json", "API v1");
        });

        return app;
    }
}
```
