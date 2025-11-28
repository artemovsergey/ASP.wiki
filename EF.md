# AppContext

```Csharp
public class ModuleBankAppContext : DbContext
{
    public DbSet<Account> Accounts { get; set; }
    public DbSet<Transaction> Transactions { get; set; }
    public DbSet<OutboxMessage> Outbox => Set<OutboxMessage>();
    public DbSet<InboxMessage> Inbox => Set<InboxMessage>();
    public DbSet<AuditMessage> Audit => Set<AuditMessage>();

    public DbSet<InboxErrorLetter> InboxErrorLetters => Set<InboxErrorLetter>();

    public ModuleBankAppContext(DbContextOptions<ModuleBankAppContext> opt)
        : base(opt)
    {
        AppContext.SetSwitch("Npgsql.EnableLegacyTimestampBehavior", true);
    }

    public async Task AccrueInterestAsync(Guid accountId)
    {
        const string sql = "CALL public.accrue_interest({0})";
        await Database.ExecuteSqlRawAsync(sql, accountId);
    }

    protected override void OnModelCreating(ModelBuilder modelBuilder)
    {
        modelBuilder.HasPostgresExtension("btree_gist");

        modelBuilder.ApplyConfiguration(new AccountConfiguration());
        modelBuilder.ApplyConfiguration(new TransactionConfiguration());

        base.OnModelCreating(modelBuilder);

        modelBuilder.Entity<OutboxMessage>(eb =>
        {
            eb.ToTable("outbox_messages");
            eb.HasKey(x => x.Id);
            eb.Property(x => x.Type).IsRequired().HasMaxLength(512);
            eb.Property(x => x.Payload).IsRequired().HasColumnType("jsonb");
            eb.Property(x => x.Status).HasConversion<short>().IsRequired();
        });

        modelBuilder.Entity<InboxMessage>(eb =>
        {
            eb.ToTable("inbox_messages");
            eb.HasKey(x => x.Id);
            eb.Property(x => x.Type).HasMaxLength(512);
            eb.Property(x => x.Payload).IsRequired().HasColumnType("jsonb");
            eb.Property(x => x.ReceivedAtUtc);
        });

        modelBuilder.Entity<InboxErrorLetter>(eb =>
        {
            eb.ToTable("inbox_error_letters");
            eb.HasKey(x => x.Id);
            eb.Property(x => x.Handler).HasMaxLength(512);
            eb.Property(x => x.Error).HasMaxLength(512);
            eb.Property(x => x.Payload).IsRequired().HasColumnType("jsonb");
            eb.Property(x => x.ReceivedAtUtc);
        });

        modelBuilder.Entity<AuditMessage>(eb =>
        {
            eb.ToTable("audit_messages");
            eb.HasKey(x => x.Id);
            eb.Property(x => x.Payload).IsRequired().HasColumnType("jsonb");
            eb.Property(x => x.ReceivedAtUtc);
        });
    }
}
```

# Initial DbSet

```Csharp
public DbSet<User> Users => Set<User>();
```


# Converters

```Csharp
public class DateTimeToCharConverter : ValueConverter<DateTime, string>
{
    public DateTimeToCharConverter() : base(
        dateTime => dateTime.ToString("yyyyMMdd", CultureInfo.InvariantCulture),
        stringValue => DateTime.ParseExact(stringValue, "yyyyMMdd", CultureInfo.InvariantCulture)
    )
    {
    }
}
```

# Configuration


```Csharp
 protected override void OnModelCreating(ModelBuilder modelBuilder)
    {
        modelBuilder.ApplyConfiguration(new GameMapping());
        // modelBuilder.ApplyConfiguration(new UserMapping());
        
        base.OnModelCreating(modelBuilder);
    }
```

```Csharp
public class GameMapping : IEntityTypeConfiguration<Game>
{
    public void Configure(EntityTypeBuilder<Game> builder)
    {
        builder.ToTable("Games").HasKey(g => g.Id);
        builder.Property(g => g.CreatedAt)
                .HasColumnType("timestamp with time zone");
        //.HasConversion(new DateTimeToCharConverter());

        builder.Property(g => g.Status).HasConversion<string>();
        builder.Property(g => g.Result).HasConversion<string>();
        builder.Property(g => g.CurrentMove).HasConversion<string>();
        builder.Property(g => g.Board).HasConversion(
            v => JsonSerializer.Serialize(v, (JsonSerializerOptions?)null),
            v => JsonSerializer.Deserialize<string?[][]>(v, (JsonSerializerOptions?)null)!);

        builder.Property(g => g.Board)
            .HasConversion(
                v => JsonSerializer.Serialize(v, (JsonSerializerOptions?)null),
                v => JsonSerializer.Deserialize<string?[][]>(v, (JsonSerializerOptions?)null)!)
            .Metadata.SetValueComparer(
                new ValueComparer<string?[][]>(
                    (c1, c2) => c1!.SequenceEqual(c2!), // Сравниваем массивы поэлементно
                    c => c.Aggregate(0, (a, v) => HashCode.Combine(a, v.GetHashCode())), // Вычисляем хеш-код
                    c => c.Select(x => x.ToArray()).ToArray())); // Создаем глубокую копию для snapshot
        
        
        // builder.HasOne(g => g.User)
        //        .WithMany(user => user.Games)
        //        .HasPrincipalKey(g =>g.Id)
        //        .HasForeignKey(u => u.UserId);

        // Seed
         builder.HasData(
             new Game
             {
                 Id = new Guid("b8aa36a5-9094-4dbd-80a5-444fcb92d3a4"), // Укажите явный Id (если есть)
                 Board = new string?[][] 
                 {
                     new string?[] { "X", "O", null },
                     new string?[] { null, "X", "O" },
                     new string?[] { "O", null, "X" }
                 },
                 CreatedAt = new DateTime(2023, 1, 1, 0, 0, 0, DateTimeKind.Utc)
                 
             }
         );
    }
}
```


# Migration

```Csharp
if (app.Environment.IsProduction())
{
    using var scope = app.Services.CreateScope();
    var dbContext = scope.ServiceProvider.GetRequiredService<ModuleBankAppContext>();
    dbContext.Database.EnsureDeleted();
    dbContext.Database.Migrate();
    var sql = File.ReadAllText("Infrastructure/Data/Procedures/accrue_interest.sql");
    await dbContext.Database.ExecuteSqlRawAsync(sql);
}
```

# FluentAPI

## OnModelCreating

```Csharp
 protected override void OnModelCreating(ModelBuilder modelBuilder)
 {
     // Configure indexes and relationships
     ConfigureEntityRelationships(modelBuilder);

     // Seed initial data
     SeedInitialData(modelBuilder);

     // Configure property conversions for User entity
     ConfigureUserPropertyConversions(modelBuilder);
 }

 // Configure indexes and relationships
 private void ConfigureEntityRelationships(ModelBuilder modelBuilder)
 {
     // Ensure Username is unique
     modelBuilder.Entity<User>().HasIndex(u => u.Username).IsUnique();

     // Configure one-to-many relationship between User and Record entities
     modelBuilder.Entity<Record>()
         .HasOne(p => p.User)
         .WithMany(u => u.Records)
         .HasForeignKey(p => p.UserId)
         .OnDelete(DeleteBehavior.Cascade);

     // Auto-include navigation property Records when querying User
     modelBuilder.Entity<User>()
         .Navigation(u => u.Records).AutoInclude();
 }

 // Seed initial data
 private void SeedInitialData(ModelBuilder modelBuilder)
 {
     var user = User.CreateUser(new Username("SuperAdmin2077CP"),
         new Password(HashPassword("qwerty28042002")),
         new Email("string@mail.com", true),
         Role.Admin,
         "ConfirmToken");

     var record = new Record
     {
         Id = Guid.NewGuid(),
         Title = "My day",
         Url = new Uri("https://www.youtube.com/"),
         DateCreated = DateTime.Now,
         DeadLine = DateTime.Now.AddMonths(1),
         Likes = 183,
         DisLikes = 13,
         IsPrivate = false,
         UserId = user.Id,
     };

     // Add initial data to User and Record entities
     modelBuilder.Entity<User>().HasData(user);
     modelBuilder.Entity<Record>().HasData(record);
 }

 // Hash a password
 private string HashPassword(string password)
 {
     var hashedBytes = SHA256.HashData(Encoding.UTF8.GetBytes(password));
     var hash = BitConverter.ToString(hashedBytes).Replace("-", "").ToLower();
     return hash;
 }

 // Configure property conversions for User entity
 private void ConfigureUserPropertyConversions(ModelBuilder modelBuilder)
 {
     // Configure conversion for Username property
     modelBuilder.Entity<User>()
         .Property(u => u.Username)
         .HasConversion(
             u => u.Value,
             u => new Username(u));

     // Configure conversion for Password property
     modelBuilder.Entity<User>()
         .Property(u => u.Password)
         .HasConversion(
             p => p.Value,
             p => new Password(p));

     // Configure conversion for Email property
     modelBuilder.Entity<User>()
         .Property(u => u.Email)
         .HasConversion(
             e => e.Value,
             e => new Email(e, true));
 }
```

# Тестовые данные

```Csharp
protected override void OnModelCreating(ModelBuilder modelBuilder)
{
    base.OnModelCreating(modelBuilder);

    //seed categories
    modelBuilder.Entity<Country>().HasData(new Country { CountryId = 1, Name = "Belgium" });
    modelBuilder.Entity<Country>().HasData(new Country { CountryId = 2, Name = "Germany" });
    modelBuilder.Entity<Country>().HasData(new Country { CountryId = 3, Name = "Netherlands" });
    modelBuilder.Entity<Country>().HasData(new Country { CountryId = 4, Name = "USA" });
    modelBuilder.Entity<Country>().HasData(new Country { CountryId = 5, Name = "Japan" });
    modelBuilder.Entity<Country>().HasData(new Country { CountryId = 6, Name = "China" });
    modelBuilder.Entity<Country>().HasData(new Country { CountryId = 7, Name = "UK" });
    modelBuilder.Entity<Country>().HasData(new Country { CountryId = 8, Name = "France" });
    modelBuilder.Entity<Country>().HasData(new Country { CountryId = 9, Name = "Brazil" });

    modelBuilder.Entity<JobCategory>().HasData(new JobCategory(){JobCategoryId = 1, JobCategoryName = "Pie research"});
    modelBuilder.Entity<JobCategory>().HasData(new JobCategory(){JobCategoryId = 2, JobCategoryName = "Sales"});
    modelBuilder.Entity<JobCategory>().HasData(new JobCategory(){JobCategoryId = 3, JobCategoryName = "Management"});
    modelBuilder.Entity<JobCategory>().HasData(new JobCategory(){JobCategoryId = 4, JobCategoryName = "Store staff"});
    modelBuilder.Entity<JobCategory>().HasData(new JobCategory(){JobCategoryId = 5, JobCategoryName = "Finance"});
    modelBuilder.Entity<JobCategory>().HasData(new JobCategory(){JobCategoryId = 6, JobCategoryName = "QA"});
    modelBuilder.Entity<JobCategory>().HasData(new JobCategory(){JobCategoryId = 7, JobCategoryName = "IT"});
    modelBuilder.Entity<JobCategory>().HasData(new JobCategory(){JobCategoryId = 8, JobCategoryName = "Cleaning"});
    modelBuilder.Entity<JobCategory>().HasData(new JobCategory(){JobCategoryId = 9, JobCategoryName = "Bakery"});

    modelBuilder.Entity<Employee>().HasData(new Employee
    {
        EmployeeId = 1,
        CountryId = 1,
        MaritalStatus = MaritalStatus.Single,
        BirthDate = new DateTime(1979, 1, 16),
        City = "Brussels",
        Email = "bethany@bethanyspieshop.com",
        FirstName = "Bethany",
        LastName = "Smith",
        Gender = Gender.Female,
        PhoneNumber = "324777888773",
        Smoker = false,
        Street = "Grote Markt 1",
        Zip = "1000",
        JobCategoryId = 1,
        Comment = "Lorem Ipsum",
        ExitDate = null,
        JoinedDate = new DateTime(2015, 3, 1),
        Latitude = 50.8503, 
        Longitude = 4.3517
    });
}
```

# Генерация контроллеров и конечных точек
Если класс контекста лежит в другом проекте, то рядом с классом контекста создаем класс

```Csharp
public class ExampleContextFactory : IDesignTimeDbContextFactory<ExampleContext>
{
    public ExampleContext CreateDbContext(string[] args)
    {
        var optionsBuilder = new DbContextOptionsBuilder<ExampleContext>();
        optionsBuilder.UseNpgsql("Host=localhost;Port=5432;Database=Example;Username=postgres;Password=root");

        return new ExampleContext(optionsBuilder.Options);
    }
}
```

# AsNoTracking
API GetBooks возвращает коллекцию объектов Book. Ни одна из этих сущностей не изменяется. EF Core по умолчанию записывает все, что происходит с сущностями, которые он возвращает из запросов или добавляет в контекст. Эта функция, называемая отслеживанием изменений, является основной частью того, что делает EF Core таким мощным. Например, если код изменяет свойство Title объекта Book, EF Core записывает это изменение, а при вызове SaveChanges преобразует его в SQL-оператор UPDATE. Когда вы запрашиваете данные и не хотите вносить изменения, отключите отслеживание изменений, чтобы предотвратить случайные изменения, а также сэкономить память и процессор. На уровне запроса можно отключить отслеживание изменений с помощью метода расширения AsNoTracking.


# IAsyncEnumerable.
В отличие от IEnumerable, который возвращает синхронный перечислитель. Синхронные перечислители позволяют избежать блокировки потоков, сначала получая все записи, а затем перечисляя их. Если вы хотите отправлять записи обратно в ответ по мере их получения из базы данных, не блокируя поток, IEnumerable не подойдет. IAsyncEnumerable позволяет действию начать отправку данных ответа, как только запрос базы данных начнет получать записи из базы данных. Без IAsyncEnumerable действие должно ждать отправки ответа, пока не будут получены все записи из базы данных и не будет готово полное содержимое ответа. Хотя это действие не имеет особых преимуществ для нашего примера, оно полезно для сервисов, которые работают с большим количеством данных (или медленными запросами).


# Configuration

```csharp
public class AccountConfiguration : IEntityTypeConfiguration<Account>
{
    public void Configure(EntityTypeBuilder<Account> builder)
    {
        builder.ToTable("Accounts", schema: "public");

        builder.HasKey(a => a.Id);

        builder.Property(a => a.Type).IsRequired().HasConversion<string>().HasMaxLength(20);

        builder.Property(a => a.Currency).IsRequired().HasMaxLength(3).IsFixedLength();

        builder
            .Property(a => a.Balance)
            .IsRequired()
            .HasColumnType("decimal(18,2)")
            .HasDefaultValue(0m);

        builder.Property(a => a.InterestRate).HasColumnType("decimal(5,2)");

        builder
            .Property(a => a.CreatedAt)
            .HasColumnType("timestamp with time zone")
            .IsRequired()
            .HasDefaultValueSql("CURRENT_TIMESTAMP");

        builder.Property(a => a.ClosedAt).HasColumnType("timestamp with time zone");

        builder.Property(a => a.OwnerId).IsRequired();

        builder.Property<uint>("xmin").IsRowVersion().HasColumnName("xmin");

        builder
            .HasMany(a => a.Transactions)
            .WithOne()
            .HasForeignKey(t => t.AccountId)
            .OnDelete(DeleteBehavior.Cascade);

        // Hash-индекс для OwnerId (точечные запросы)
        builder
            .HasIndex(a => a.OwnerId)
            .HasDatabaseName("IX_Accounts_OwnerId_Hash")
            .HasMethod("HASH");

        builder
            .HasIndex(a => new { a.Type, a.Currency })
            .HasDatabaseName("IX_Accounts_Type_Currency");

        //builder.HasData(GetSampleAccounts());
    }

    // ReSharper disable once UnusedMember.Local
    private static List<Account> GetSampleAccounts()
    {
        return
        [
            new Account
            {
                Id = Guid.Parse("11111111-1111-1111-1111-111111111111"),
                Type = AccountType.Checking,
                Currency = "USD",
                Balance = 1500.00m,
                InterestRate = null,
                OwnerId = Guid.Parse("aaaaaaaa-aaaa-aaaa-aaaa-aaaaaaaaaaaa"),
            },
            new Account
            {
                Id = Guid.Parse("22222222-2222-2222-2222-222222222222"),
                Type = AccountType.Deposit,
                Currency = "EUR",
                Balance = 5000.00m,
                InterestRate = 3.5m,
                OwnerId = Guid.Parse("aaaaaaaa-aaaa-aaaa-aaaa-aaaaaaaaaaaa"),
            },
            new Account
            {
                Id = Guid.Parse("33333333-3333-3333-3333-333333333333"),
                Type = AccountType.Credit,
                Currency = "USD",
                Balance = 250.00m,
                InterestRate = 15.0m,
                OwnerId = Guid.Parse("bbbbbbbb-bbbb-bbbb-bbbb-bbbbbbbbbbbb"),
            },
            new Account
            {
                Id = Guid.Parse("44444444-4444-4444-4444-444444444444"),
                Type = AccountType.Checking,
                Currency = "GBP",
                Balance = 3200.50m,
                InterestRate = null,
                OwnerId = Guid.Parse("bbbbbbbb-bbbb-bbbb-bbbb-bbbbbbbbbbbb"),
            },
            new Account
            {
                Id = Guid.Parse("55555555-5555-5555-5555-555555555555"),
                Type = AccountType.Deposit,
                Currency = "USD",
                Balance = 10000.00m,
                InterestRate = 4.2m,
                OwnerId = Guid.Parse("cccccccc-cccc-cccc-cccc-cccccccccccc"),
            },
        ];
    }
}
```
