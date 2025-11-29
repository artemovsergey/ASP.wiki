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

# Authorization Minimal API

```csharp
    private static AuthorizationPolicy _authorizationPolicy =>
        
        new AuthorizationPolicyBuilder()
            .RequireAuthenticatedUser()
            .RequireClaim("feature", "createaccount")
            .Build();

    private static AuthorizationPolicy _authorizationPolicyAction =>
        new AuthorizationPolicyBuilder()
            .RequireAuthenticatedUser()
            .RequireClaim("scope", "write")
            .Build();
```

