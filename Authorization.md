# Policy

```csharp
builder
    .Services.AddAuthorizationBuilder()
    .AddPolicy(
        "AllowAll",
        policy =>
        {
            policy.RequireAssertion(_ => true); // всегда разрешено
        }
    );
```

# Cors

```csharp
builder.Services.AddCors(options =>
{
    options.AddPolicy(
        "AllowAll",
        c =>
        {
            c.AllowAnyOrigin().AllowAnyMethod().AllowAnyHeader();
        }
    );
});
```