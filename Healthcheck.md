# Services

```csharp
builder.Services.AddHealthCheckServices(config);
```


# HealthCheckServices

```csharp
public static class HealthCheckServices
{
    public static IServiceCollection AddHealthCheckServices(
        this IServiceCollection services,
        IConfiguration config
    )
    {
        services
            .AddHealthChecks()
            // Проверка подключения к БД
            .AddNpgSql(config.GetConnectionString("PostgreSQL")!, name: "Postgres")
            // Проверка RabbitMQ
            .AddCheck<RabbitMqHealthCheck>("RabbitMQ")
            // Проверка Outbox
            .AddCheck<OutboxHealthCheck>("OutboxPending");

        return services;
    }
}

public class RabbitMqHealthCheck : IHealthCheck
{
    private readonly IOptions<EventBusOptions> _options;
    private readonly ILogger<RabbitMqHealthCheck> _logger;

    public RabbitMqHealthCheck(
        IOptions<EventBusOptions> options,
        ILogger<RabbitMqHealthCheck> logger
    )
    {
        _options = options;
        _logger = logger;
    }

    public async Task<HealthCheckResult> CheckHealthAsync(
        HealthCheckContext context,
        CancellationToken cancellationToken = default
    )
    {
        try
        {
            var rmqConnection = new EventBusConnection(_options);
            var rmqChannel = await rmqConnection.CreateChannelAsync();
            await rmqChannel.CloseAsync();

            _logger.LogInformation("HEALTH CHECK: RabbitMQ connection OK");
            return HealthCheckResult.Healthy();
        }
        catch (Exception ex)
        {
            _logger.LogError(ex, "HEALTH CHECK: RabbitMQ connection failed");
            return HealthCheckResult.Unhealthy(ex.Message);
        }
    }
}

public class OutboxHealthCheck : IHealthCheck
{
    private readonly ModuleBankAppContext _db;
    private readonly ILogger<OutboxHealthCheck> _logger;

    public OutboxHealthCheck(ModuleBankAppContext db, ILogger<OutboxHealthCheck> logger)
    {
        _db = db;
        _logger = logger;
    }

    public async Task<HealthCheckResult> CheckHealthAsync(
        HealthCheckContext context,
        CancellationToken cancellationToken = default
    )
    {
        var pendingCount = await _db.Outbox.CountAsync(
            e => e.Status == OutboxStatus.Pending,
            cancellationToken
        );
        if (pendingCount > 100)
        {
            _logger.LogWarning(
                "HEALTH CHECK: Outbox backlog {PendingCount} pending events",
                pendingCount
            );
            return HealthCheckResult.Degraded($"Outbox backlog: {pendingCount}");
        }

        _logger.LogInformation("HEALTH CHECK: Outbox backlog OK ({PendingCount})", pendingCount);
        return HealthCheckResult.Healthy($"Outbox backlog: {pendingCount}");
    }
}
```