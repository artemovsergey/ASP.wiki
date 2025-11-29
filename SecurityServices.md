```chsarp
# SecurityMiddleware

```csharp
public static class SecurityMiddlewares
{
    public static WebApplication UseSecurityMiddlewares(
        this WebApplication app
    )
    {
        if (app.Environment.IsProduction())
        {
            app.UseHsts();
            app.UseHttpsRedirection();
        }

        app.UseCors(option => option.WithOrigins("https://localhost:4200").AllowAnyHeader().AllowAnyMethod());

        app.UseRateLimiter();
        
        return app;
    }
}
```
```