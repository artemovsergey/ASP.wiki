## 1 Использовать [JsonIgnore] на коллекцию

```cs
public class User : Base
{
    public string Name { get; set; } = string.Empty;
    public required string Login { get; set; }
    public required byte[] PasswordHash { get; set; }
    public required byte[] PasswordSalt { get; set; }
    public string Token { get; set; } = string.Empty;
    public string Avatar { get; set; } = string.Empty;

    // [JsonIgnore]
    public IEnumerable<Micropost>? Microposts { get; set; }
}
```

```cs
public class Micropost : Base
{
    public string Content { get; set; } = string.Empty;
    public string? AttachImage { get; set; } = string.Empty;
    public int UserId { get; set; }
    public User? User { get; set; }
}
```

## 2 Настройка сериализатора

```cs
public static class ControllerService
{
    public static IServiceCollection AddControllerServices(this IServiceCollection services)
    {
        services
            .AddControllers()
            .AddJsonOptions(options =>
            {
                options.JsonSerializerOptions.ReferenceHandler = ReferenceHandler.IgnoreCycles;
                options.JsonSerializerOptions.DefaultIgnoreCondition =
                    JsonIgnoreCondition.WhenWritingNull;
            });

        return services;
    }
}
```

## 3 Dto 

## 4 Анонимные типы

```cs
public List<object> GetMicropostsByUser(int id)
{
    var microposts = db.Microposts
        .Include(m => m.User)
        .Where(m => m.UserId == id)
        .Select(m => new 
        {
            m.Id,
            m.Content,
            m.AttachImage,
            m.CreatedAt,
            User = m.User != null ? new 
            {
                m.User.Id,
                m.User.Name,
                m.User.Avatar
            } : null
        })
        .ToList<object>();
    
    return microposts;
}
```
