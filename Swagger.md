# Package

```xml
  <ItemGroup>
    <PackageReference Include="Swashbuckle.AspNetCore" Version="8.1.2" />
    <PackageReference Include="Swashbuckle.AspNetCore.Annotations" Version="8.1.1" />
    <PackageReference Include="Swashbuckle.AspNetCore.Filters" Version="8.0.2" />
  </ItemGroup>
```

# Swagger Services

```Csharp
public static class SwaggerServices
{
    public static IServiceCollection AddSwaggerServices(this IServiceCollection services)
    {
        services.AddSwaggerGen(c =>
        {
            var xmlFile = $"{Assembly.GetExecutingAssembly().GetName().Name}.xml";
            var xmlPath = Path.Combine(AppContext.BaseDirectory, xmlFile);

            c.IncludeXmlComments(xmlPath);
            c.UseAllOfToExtendReferenceSchemas();

            c.SwaggerDoc(
                "api",
                new OpenApiInfo
                {
                    Title = "Банковские счета",
                    Version = "v1",
                    Description = "Микросервис для управления банковскими счетами",
                    Contact = new OpenApiContact
                    {
                        Url = new Uri("https://github.com/artemovsergey/ModuleBankApp"),
                        Email = "artik3314@gmail.com",
                    },
                }
            );

            c.SwaggerDoc(
                "events",
                new OpenApiInfo
                {
                    Title = "События предметной области",
                    Version = "v1",
                    Description = "Контракты событий (EventBus) для интеграции",
                }
            );

            c.DocumentFilter<EnumDocumentFilter>();

            // фильтруем, какие endpoints попадают в какой документ
            c.DocInclusionPredicate(
                (docName, apiDesc) =>
                {
                    if (docName == "api")
                    {
                        // в API идут все, кроме событий
                        return !apiDesc
                            .ActionDescriptor.EndpointMetadata.OfType<TagsAttribute>()
                            .Any(t => t.Tags.Contains("Events"));
                    }

                    if (docName == "events")
                    {
                        // в Events идут только помеченные тегом "Events"
                        if (
                            apiDesc
                                .ActionDescriptor.EndpointMetadata.OfType<TagsAttribute>()
                                .Any(t => t.Tags.Contains("Events"))
                        )
                        {
                            return true;
                        }

                        // или если вход/выход реализует IEvent
                        var returnType = apiDesc
                            .ActionDescriptor.EndpointMetadata.OfType<ProducesResponseTypeAttribute>()
                            .Select(a => a.Type)
                            .FirstOrDefault();

                        if (returnType != null && typeof(IEvent).IsAssignableFrom(returnType))
                            return true;
                    }

                    return false;
                }
            );

            c.EnableAnnotations();

            c.SchemaFilter<ErrorResponseSchemaFilter>();
            c.SchemaFilter<EnumTypesSchemaFilter>(xmlPath);
            c.OperationFilter<ErrorResponseOperationFilter>();

            c.AddSecurityDefinition(
                "Bearer",
                new OpenApiSecurityScheme
                {
                    Description = "Authorization using jwt token. Example: \"Bearer {token}\"",
                    Name = "Authorization",
                    In = ParameterLocation.Header,
                    Type = SecuritySchemeType.ApiKey,
                }
            );

            c.AddSecurityRequirement(
                new OpenApiSecurityRequirement
                {
                    {
                        new OpenApiSecurityScheme
                        {
                            Reference = new OpenApiReference
                            {
                                Type = ReferenceType.SecurityScheme,
                                Id = "Bearer",
                            },
                        },
                        []
                    },
                }
            );
        });

        return services;
    }
}
```

# Swagger Middlewares

```Csharp
public static class SwaggerMiddlewares
{
    public static WebApplication UseSwaggerMiddleware(this WebApplication app)
    {
        app.UseSwagger();
        app.UseSwaggerUI(c =>
        {
            c.SwaggerEndpoint("/swagger/v1/swagger.json", "Крестики-Нолики API");
            c.RoutePrefix = string.Empty;
        });
        
        app.MapOpenApi();
        
        return app;
    }
}
```

# Filters

```Csharp
// Фильтр для добавления примеров ErrorResponse
public class ErrorResponseSchemaFilter : ISchemaFilter
{
    public void Apply(OpenApiSchema schema, SchemaFilterContext context)
    {
        if (context.Type == typeof(ErrorResponse))
        {
            schema.Example = new OpenApiObject
            {
                ["statusCode"] = new OpenApiString("400"),
                ["message"] = new OpenApiString("Invalid request"),
                ["detail"] = new OpenApiString("The 'id' parameter must be a positive number")
            };
        }
    }
}


public class ErrorResponseOperationFilter : IOperationFilter
{
    public void Apply(OpenApiOperation operation, OperationFilterContext context)
    {
        var statusCodes = new Dictionary<string, (string Message, string Detail)>
        {
            ["400"] = ("Invalid request", "The 'id' parameter must be a positive number"),
            ["404"] = ("Resource not found", "The requested resource was not found"),
            ["409"] = ("Conflict", "Поле занято"),
            ["412"] = ("Precondition failed", "Несогласованное состояние объекта Game"),
            ["500"] = ("Internal server error", "An unexpected error occurred")
        };

        foreach (var (code, (message, detail)) in statusCodes)
        {
            if (operation.Responses.TryGetValue(code, out var response) &&
                response.Content.TryGetValue("application/json", out var mediaType))
            {
                mediaType.Example = new OpenApiObject
                {
                    ["statusCode"] = new OpenApiInteger(int.Parse(code)),
                    ["message"] = new OpenApiString(message),
                    ["detail"] = new OpenApiString(detail)
                };
            }
        }
    }
}
```

# Swagger Middleware

```csharp
public static class SwaggerMiddleware
{
    // ReSharper disable once UnusedMethodReturnValue.Global
    public static WebApplication UseSwaggerMiddleware(this WebApplication app)
    {
        //app.MapOpenApi();
        app.UseSwagger();
        app.UseSwaggerUI(c =>
        {
            c.SwaggerEndpoint("/swagger/api/swagger.json", "Банковские счета v1");
            c.SwaggerEndpoint("/swagger/events/swagger.json", "События v1");
        });

        return app;
    }
}
```
