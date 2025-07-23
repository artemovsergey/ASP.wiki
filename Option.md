```Csharp
public record GameSettings(int Id, string Name);
```

```Csharp
builder.Services.Configure<GameSettings>(builder.Configuration.GetSection("GameSettings"));

var gameSettings = builder.Configuration.GetSection("GameSettings").Get<GameSettings>();

```