# Hangfire Services

```xml
    <PackageReference Include="Hangfire.AspNetCore" Version="1.8.20" />
    <PackageReference Include="Hangfire.PostgreSql" Version="1.20.12" />
```

```csharp
public static class HangfireServices
{
    public static IServiceCollection AddHangfireServices(
        this IServiceCollection services,
        IConfiguration config
    )
    {
        services.AddHangfire(x =>
            x.UsePostgreSqlStorage(options =>
            {
                options.UseNpgsqlConnection(config.GetConnectionString("HangfirePostgreSQL"));
            })
        );

        services.AddHangfireServer();

        services.AddTransient<InterestJobService>();

        return services;
    }
}
```

```csharp
public class InterestJobService(IMediator mediator)
{
    public async Task AccrueInterest()
    {
        await mediator.Send(new AccrueInterestRequest());
    }
}
```

```csharp
public record AccrueInterestRequest : IRequest<MbResult<bool>>;

public class AccrueInterestForAllHandler(
    ModuleBankAppContext db,
    ILogger<AccrueInterestForAllHandler> logger
) : IRequestHandler<AccrueInterestRequest, MbResult<bool>>
{
    public async Task<MbResult<bool>> Handle(AccrueInterestRequest request, CancellationToken ct)
    {
        await using var transaction = await db.Database.BeginTransactionAsync(ct);

        try
        {
            var accountIds = await db
                .Accounts.Where(a => a.Type == AccountType.Deposit && a.InterestRate != null)
                .Select(a => a.Id)
                .ToListAsync(ct);

            foreach (var id in accountIds)
            {
                await db.Database.ExecuteSqlRawAsync("CALL public.accrue_interest({0})", id);

                var @event = new InterestAccrued
                {
                    EventId = Guid.NewGuid(),
                    OccurredAt = DateTime.Now,
                    AccountId = id,
                };

                await db.Outbox.AddAsync(
                    new OutboxMessage
                    {
                        Type = nameof(InterestAccrued),
                        Payload = JsonSerializer.Serialize(@event),
                        Status = OutboxStatus.Pending,
                    },
                    ct
                );

                await db.SaveChangesAsync(ct);
            }

            await transaction.CommitAsync(ct);

            logger.LogInformation("Interest accrued for {Count} accounts", accountIds.Count);
            return MbResult<bool>.Success(true);
        }
        catch (Exception ex)
        {
            await transaction.RollbackAsync(ct);
            logger.LogError(ex, "Error accruing interest for all accounts");
            return MbResult<bool>.Failure("Ошибка начисления процентов");
        }
    }
}
```

# HangfireMiddleware

```csharp
public static class HangfireMiddleware
{
    public static WebApplication UseHangfireMiddleware(this WebApplication app)
    {
        app.UseHangfireDashboard(
            "/hangfire",
            new DashboardOptions { Authorization = [new HangfireAuthorizationFilter()] }
        );

        app.MapPost(
                "/test-accrue-interest",
                async (IMediator mediator) =>
                {
                    var result = await mediator.Send(new AccrueInterestRequest());
                    return result.IsSuccess
                        ? Results.Ok(result.Value)
                        : Results.BadRequest(result.Error);
                }
            )
            .WithTags("Hangfire")
            .WithName("TestAccrueInterest")
            .WithSummary("Проверка метода для вызова хранимой процедуры начисления процентов")
            .WithDescription("Возвращает результат процедуры")
            .Produces(StatusCodes.Status401Unauthorized)
            .RequireAuthorization();

        app.MapPost(
                "/test-cron-job",
                () =>
                {
                    RecurringJob.TriggerJob("accrue-interest-job");
                    return Results.Ok("Cron job triggered");
                }
            )
            .WithTags("Hangfire")
            .WithName("TestAccrueInterestCronJob")
            .WithSummary("Проверка сron jon начисления процентов")
            .WithDescription("Возвращает результат задачи")
            .Produces(StatusCodes.Status401Unauthorized)
            .RequireAuthorization();
        ;

        RecurringJob.AddOrUpdate<InterestJobService>(
            "accrue-interest-job",
            job => job.AccrueInterest(),
            Cron.Daily
        );

        return app;
    }
}
```

# HangFireAuthorizationFilter

```csharp
public class HangfireAuthorizationFilter : IDashboardAuthorizationFilter
{
    public bool Authorize(DashboardContext context) => true;
}
```
