# ⚠️ Внимание: Microsoft.OpenApi v2.x

**Все коды ниже НЕ РАБОТАЮТ с Microsoft.OpenApi v2.x + Swashbuckle v10+**

Что изменилось:
| Тип v1.x | Статус в v2.x |
|----------|---------------|
| `IDocumentFilter` / `ISchemaFilter` / `IOperationFilter` | **Удалены** — используйте `Microsoft.AspNetCore.OpenApi` transformers |
| `IOpenApiAny`, `OpenApiString`, `OpenApiObject`, `OpenApiInteger`, `OpenApiBoolean`, `OpenApiNull` | **Удалены** |
| `IOpenApiSchema.Type` (set) | **Read-only** — `JsonSchemaType?` |
| `IOpenApiSchema.Enum` (set) | **Read-only** — `IList<JsonNode>` |
| `IOpenApiSchema.Format` (set) | **Read-only** |

**Вместо фильтров:**
- Для enum → `JsonStringEnumConverter` в `ConfigureHttpJsonOptions`
- Для примеров → `IExamplesProvider<T>` от Swashbuckle (пакет `Swashbuckle.AspNetCore.Annotations`)
- Для кастомизации схем → `SchemaGeneratorOptions` в `AddSwaggerGen`
- Для кастомизации документа → `Microsoft.AspNetCore.OpenApi.OpenApiOptions.Transformer`

---

# EnumTypeSchemaFilter (DEPRECATED — не работает в v2.x)

```csharp
public class EnumTypesSchemaFilter : ISchemaFilter
{
    // ...
    public void Apply(OpenApiSchema schema, SchemaFilterContext context)
    {
        if (context.Type.IsEnum)
        {
            schema.Description = string.Join(
                ", ",
                Enum.GetNames(context.Type)
                    .Select(name => $"{name} = {(int)Enum.Parse(context.Type, name)}")
            );
        }
    }
}
```

# SwaggerFilters (DEPRECATED — не работает в v2.x)

```csharp
public class EnumDocumentFilter : IDocumentFilter
{
    public void Apply(OpenApiDocument swaggerDoc, DocumentFilterContext context)
    {
        // ...
        schema.Type = "string";    // Ошибка: IOpenApiSchema.Type read-only
        schema.Enum = ...;         // Ошибка: IOpenApiSchema.Enum read-only
    }
}

public class ErrorResponseSchemaFilter : ISchemaFilter
{
    public void Apply(OpenApiSchema schema, SchemaFilterContext context)
    {
        // Ошибка: OpenApiObject, OpenApiString, OpenApiBoolean, OpenApiNull не существуют в v2.x
        schema.Example = new OpenApiObject
        {
            ["isSuccess"] = new OpenApiBoolean(false),
            ["value"] = new OpenApiNull(),
            ["error"] = new OpenApiString("..."),
        };
    }
}

public class ErrorResponseOperationFilter : IOperationFilter
{
    public void Apply(OpenApiOperation operation, OperationFilterContext context)
    {
        // Ошибка: OpenApiObject, OpenApiInteger, OpenApiString не существуют в v2.x
        mediaType.Example = new OpenApiObject
        {
            ["isSuccess"] = new OpenApiBoolean(false),
            ["value"] = null,
            ["error"] = new OpenApiString("..."),
        };
    }
}
```
