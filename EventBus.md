# Package

```xml
    <PackageReference Include="Polly" Version="8.6.2" />
    <PackageReference Include="RabbitMQ.Client" Version="7.1.2" />
```

# EventBusServices

```csharp
public static class EventBusServices
{
    public static IServiceCollection AddEventBusServices(
        this IServiceCollection services,
        IConfiguration config
    )
    {
        services.Configure<EventBusOptions>(config.GetSection("RabbitMq"));

        services.AddSingleton<IEventBusConnection, EventBusConnection>();
        services.AddSingleton<IEventBusService, EventBusService>();

        services.AddHostedService<CreateAccountProducer>();
        services.AddHostedService<InterestAccruedProducer>();
        services.AddHostedService<MoneyCreditedProducer>();
        services.AddHostedService<MoneyDebitedProducer>();
        services.AddHostedService<MoneyDebitedProducer>();
        services.AddHostedService<TransferCompletedProducer>();

        services.AddHostedService<AntifraudConsumer>();
        services.AddHostedService<CreateAccountConsumer>();
        services.AddHostedService<AuditConsumer>();

        return services;
    }
}
```

# EventBusOption

```csharp
public class EventBusOptions
{
    public string HostName { get; set; } = "rabbitmq";
    public string UserName { get; set; } = "guest";
    public string Password { get; set; } = "guest";
    public string VirtualHost { get; set; } = "/";
    public string ExchangeName { get; set; } = "account.events";
    public int Port { get; set; } = 5672;
}
```

# EventBusConnection

```csharp
public interface IEventBusConnection : IDisposable
{
    Task<IChannel> CreateChannelAsync();
}

public class EventBusConnection : IEventBusConnection
{
    private readonly IConnection _connection;

    public EventBusConnection(IOptions<EventBusOptions> options)
    {
        var factory = new ConnectionFactory
        {
            HostName = options.Value.HostName,
            Port = options.Value.Port,
            UserName = options.Value.UserName,
            Password = options.Value.Password,
            VirtualHost = options.Value.VirtualHost,
        };
        _connection = factory.CreateConnectionAsync().GetAwaiter().GetResult();
    }

    public async Task<IChannel> CreateChannelAsync()
    {
        var channel = await _connection.CreateChannelAsync();
        return channel;
    }

    public void Dispose()
    {
        _connection?.Dispose();
    }
}
```

# EventBusService

```csharp
public class EventBusService(
    IEventBusConnection eventBusConnection,
    IOptions<EventBusOptions> options,
    IHttpContextAccessor httpContextAccessor
) : IEventBusService
{
    public async Task PublishAsync<T>(
        T @event,
        string routeKey,
        CancellationToken cancellationToken = default
    )
    {
        await using var channel = await eventBusConnection.CreateChannelAsync();

        var httpContext = httpContextAccessor.HttpContext;
        Guid.TryParse(httpContext?.Items["X-Correlation-Id"]?.ToString(), out var correlationId);

        var ownerIdClaim = httpContextAccessor.HttpContext?.User.FindFirstValue(
            ClaimTypes.NameIdentifier
        );
        Guid.TryParse(ownerIdClaim, out var causationId);

        var envelope = EventEnvelope<T>.Create(
            payload: @event,
            source: "account-service",
            correlationId: correlationId,
            causationId: causationId
        );

        var props = new BasicProperties();
        props.Persistent = true;
        props.Headers = new Dictionary<string, object>
        {
            { "X-Correlation-Id", envelope.Meta.CorrelationId.ToString() },
            { "X-Causation-Id", envelope.Meta.CausationId.ToString() },
            { "Source", envelope.Meta.Source },
            { "Version", envelope.Meta.Version },
        }!;

        var json = JsonSerializer.Serialize(envelope);
        var body = Encoding.UTF8.GetBytes(json).AsMemory();

        await channel.BasicPublishAsync(
            exchange: options.Value.ExchangeName,
            routingKey: routeKey,
            mandatory: false,
            basicProperties: props,
            body: body,
            cancellationToken: cancellationToken
        );
    }
}
```

# Producer

```csharp
public class CreateAccountProducer(
    IEventBusService eventBus,
    ILogger<CreateAccountProducer> logger,
    IServiceScopeFactory scopedFactory
) : BackgroundService
{
    private static readonly Random Random = new Random();

    protected override async Task ExecuteAsync(CancellationToken stoppingToken)
    {
        while (!stoppingToken.IsCancellationRequested)
        {
            using var scope = scopedFactory.CreateScope();
            var db = scope.ServiceProvider.GetRequiredService<ModuleBankAppContext>();

            var publishEvents = await db
                .Outbox.Where(e =>
                    e.Status == OutboxStatus.Pending && e.Type == nameof(AccountOpened)
                )
                .ToListAsync(cancellationToken: stoppingToken);

            foreach (var @event in publishEvents)
            {
                var stopwatch = Stopwatch.StartNew();

                try
                {
                    await Policy
                        .Handle<Exception>()
                        .WaitAndRetryAsync(
                            retryCount: 5,
                            sleepDurationProvider: attempt =>
                            {
                                var exponential = Math.Pow(2, attempt); // 2, 4, 8, 16, 32 сек
                                var jitter = Random.NextDouble(); // 0..1 сек случайно
                                return TimeSpan.FromSeconds(exponential + jitter);
                            },
                            onRetry: (ex, ts, attempt, _) =>
                            {
                                logger.LogWarning(
                                    ex,
                                    "\n Ошибка при публикации события {@LogContext} \n",
                                    new
                                    {
                                        EventId = @event.Id,
                                        Type = @event.Type,
                                        Retry = attempt,
                                        Delay = ts,
                                    }
                                );
                            }
                        )
                        .ExecuteAsync(() =>
                            eventBus.PublishAsync(@event, "account.opened", stoppingToken)
                        );

                    stopwatch.Stop();

                    logger.LogInformation(
                        "\n Событие опубликовано {@LogContext} \n",
                        new
                        {
                            EventId = @event.Id,
                            Type = @event.Type,
                            LatencyMs = stopwatch.ElapsedMilliseconds,
                        }
                    );

                    @event.Status = OutboxStatus.Published;
                    db.Entry(@event).State = EntityState.Modified;
                    await db.SaveChangesAsync(stoppingToken);
                    // TODO Update with batch
                }
                catch (Exception ex)
                {
                    stopwatch.Stop();

                    @event.Status = OutboxStatus.Failed;
                    db.Entry(@event).State = EntityState.Modified;
                    await db.SaveChangesAsync(stoppingToken);

                    logger.LogError(
                        ex,
                        "\n Не удалось опубликовать событие {@LogContext} \n",
                        new
                        {
                            EventId = @event.Id,
                            Type = @event.Type,
                            LatencyMs = stopwatch.ElapsedMilliseconds,
                        }
                    );

                    continue;
                }
            }

            await Task.Delay(TimeSpan.FromSeconds(20), stoppingToken);
        }
    }
}


/*

- Задержка Task.Delay(20s) фиксированная → это значит,
что при большом потоке событий будут задержки.
Лучше использовать polling interval на основе нагрузки или механизм CDC (Change Data Capture).

- При переводе в Failed событие фактически теряется
(нет ретраев в будущем). Лучше сделать стратегию "Dead Letter" или "Requeue".

*/
```

# Consumer

```csharp
public class AntifraudConsumer(
    IServiceScopeFactory scopeFactory,
    IEventBusConnection connection,
    IOptions<EventBusOptions> options
) : BackgroundService
{
    private readonly EventBusOptions _options = options.Value;

    protected override async Task ExecuteAsync(CancellationToken stoppingToken)
    {
        var channel = await connection.CreateChannelAsync();

        var consumer = new AsyncEventingBasicConsumer(channel);
        consumer.ReceivedAsync += async (_, ea) =>
        {
            var message = Encoding.UTF8.GetString(ea.Body.ToArray());

            using var scope = scopeFactory.CreateScope();
            var repo = scope.ServiceProvider.GetRequiredService<IAccountRepository>();

            switch (ea.RoutingKey)
            {
                case "client.blocked":
                    var blocked = JsonSerializer.Deserialize<ClientBlocked>(message);
                    await repo.FreezeAccount(blocked!.ClientId, true);
                    break;

                case "client.unblocked":
                    var unblocked = JsonSerializer.Deserialize<ClientUnblocked>(message);
                    await repo.FreezeAccount(unblocked!.ClientId, false);
                    break;
            }

            await channel.BasicAckAsync(ea.DeliveryTag, false, stoppingToken);
        };

        await channel.BasicConsumeAsync(
            "account.antifraud",
            false,
            consumer,
            cancellationToken: stoppingToken
        );
    }
}
```

# Setup queue

```csharp
var connection = app.Services.GetRequiredService<IEventBusConnection>();
await EventBusSetup.SetupQueuesAsync(connection);
```


```csharp
public static class EventBusSetup
{
    private const String ExchangeName = "account.events";

    public static async Task SetupQueuesAsync(
        IEventBusConnection connection,
        CancellationToken ct = default
    )
    {
        await using var channel = await connection.CreateChannelAsync();

        // 1. Создаём Topic Exchange
        await channel.ExchangeDeclareAsync(
            exchange: ExchangeName,
            type: ExchangeType.Topic,
            durable: true,
            cancellationToken: ct
        );

        // 2. Очередь account.crm (ловит account.*)
        await channel.QueueDeclareAsync(
            queue: "account.crm",
            durable: true,
            exclusive: false,
            autoDelete: false,
            cancellationToken: ct
        );

        await channel.QueueBindAsync(
            queue: "account.crm",
            exchange: ExchangeName,
            routingKey: "account.*",
            cancellationToken: ct
        );

        // 3. Очередь account.notifications (ловит money.*)
        await channel.QueueDeclareAsync(
            queue: "account.notifications",
            durable: true,
            exclusive: false,
            autoDelete: false,
            cancellationToken: ct
        );

        await channel.QueueBindAsync(
            queue: "account.notifications",
            exchange: ExchangeName,
            routingKey: "money.*",
            cancellationToken: ct
        );

        // 4. Очередь account.antifraud (ловит client.*)
        await channel.QueueDeclareAsync(
            queue: "account.antifraud",
            durable: true,
            exclusive: false,
            autoDelete: false,
            cancellationToken: ct
        );

        await channel.QueueBindAsync(
            queue: "account.antifraud",
            exchange: ExchangeName,
            routingKey: "client.*",
            cancellationToken: ct
        );

        // 5. Очередь account.audit (ловит всё: #)
        await channel.QueueDeclareAsync(
            queue: "account.audit",
            durable: true,
            exclusive: false,
            autoDelete: false,
            cancellationToken: ct
        );

        await channel.QueueBindAsync(
            queue: "account.audit",
            exchange: ExchangeName,
            routingKey: "#",
            cancellationToken: ct
        );
    }
}
```

# Envelope

```csharp
public sealed record Meta(string Version, string Source, Guid CorrelationId, Guid CausationId);

public sealed record EventEnvelope<TPayload>(
    string OccurredAt, // ISO-8601 строка с суффиксом "Z"
    TPayload Payload,
    Meta Meta
)
{
    public static EventEnvelope<TPayload> Create(
        TPayload payload,
        string source,
        Guid correlationId,
        Guid causationId
    )
    {
        return new EventEnvelope<TPayload>(
            OccurredAt: DateTime.UtcNow.ToString("O"),
            Payload: payload,
            Meta: new Meta(
                Version: "v1",
                Source: source,
                CorrelationId: correlationId,
                CausationId: causationId
            )
        );
    }
}
```

# InboxMessage

```csharp
public sealed class InboxMessage
{
    public Guid Id { get; set; } // EventId
    public string? Type { get; set; } = string.Empty;
    public string Payload { get; set; } = null!;
    public DateTimeOffset ReceivedAtUtc { get; set; } = DateTimeOffset.UtcNow;
    public bool Processed { get; set; } = false;
}
```

 
# OutboxMessage and OutboxStatus

```csharp
public sealed class OutboxMessage
{
    public Guid Id { get; init; }
    public string Type { get; init; } = string.Empty;
    public string Payload { get; init; } = string.Empty; // JSON строка
    public OutboxStatus Status { get; set; } = OutboxStatus.Pending;
}

public enum OutboxStatus : short
{
    Pending = 0,
    InProgress = 1,
    Published = 2,
    Failed = 3,
}
```

# IEventBusService

```csharp
public interface IEventBusService
{
    Task PublishAsync<T>(T @event, string routekey, CancellationToken cancellationToken = default);
}

```
