```csharp
builder.Services.AddMediatR(cfg =>
    cfg.RegisterServicesFromAssembly(Assembly.GetExecutingAssembly())
);
```

- логгирование

```csharp
builder.Services.AddTransient(typeof(IRequestPreProcessor<>), typeof(LoggingBehavior<>));
```

```csharp
public class LoggingBehavior<TRequest>(ILogger<TRequest> logger) : IRequestPreProcessor<TRequest>
    where TRequest : notnull
{
    public Task Process(TRequest request, CancellationToken cancellationToken)
    {
        logger.LogInformation("Start execution features: { fName}", typeof(TRequest).Name);
        return Task.CompletedTask;
    }
}
```

- `builder.Services.AddTransient(typeof(IPipelineBehavior<,>), typeof(ValidationBehavior<,>));`


# ValidationBehavior

```csharp
public class ValidationBehavior<TRequest, TResponse> : IPipelineBehavior<TRequest, TResponse>
    where TRequest : IRequest<TResponse>
{
    private readonly IEnumerable<IValidator<TRequest>> _validators;

    public ValidationBehavior(IEnumerable<IValidator<TRequest>> validators) =>
        _validators = validators;

    public async Task<TResponse> Handle(
        TRequest request,
        RequestHandlerDelegate<TResponse> next,
        CancellationToken cancellationToken
    )
    {
        var context = new ValidationContext<TRequest>(request);
        var failures = _validators
            .Select(v => v.Validate(context))
            .SelectMany(r => r.Errors)
            .Where(e => e != null)
            .ToList();

        // ReSharper disable once InvertIf
        if (failures.Count > 0)
        {
            var errorMessage = string.Join("; ", failures.Select(e => e.ErrorMessage));

            // Пытаемся достать тип T из MbResult<T>
            var responseType = typeof(TResponse);
            if (
                !responseType.IsGenericType
                || responseType.GetGenericTypeDefinition() != typeof(MbResult<>)
            )
                throw new InvalidOperationException("TResponse must be of type MbResult<T>");

            var innerType = responseType.GetGenericArguments()[0];
            var failureMethod = typeof(MbResult<>)
                .MakeGenericType(innerType)
                .GetMethod(nameof(MbResult<object>.Failure))!;

            var failureResult = failureMethod.Invoke(null, [errorMessage]);
            return (TResponse)failureResult!;
        }

        return await next();
    }
}
```