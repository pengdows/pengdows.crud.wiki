= Extending EntityHelper for Clean Repository Patterns =

'''EntityHelper''' is designed to be extended into clean, maintainable repository classes. All the tools for building robust SQL are built-in, making it easy to create type-safe, testable repositories with custom business logic.

== Why Extend EntityHelper? ==

* **Built-in CRUD operations** - No need to reimplement basic operations
* **SQL building tools** - WrapObjectName, parameter creation, query building
* **Type safety** - Strongly typed entity mapping and coercion
* **Transaction support** - Automatic transaction participation
* **Logging integration** - Built-in operation logging
* **Testing friendly** - Easy to mock and unit test

== Basic Repository Pattern ==

<pre>
public class UserRepository : EntityHelper<User, Guid>
{
    private readonly ILogger<UserRepository> _logger;

    public UserRepository(
        IDatabaseContext context, 
        IAuditValueResolver? auditResolver = null,
        ILogger<UserRepository>? logger = null) 
        : base(context, auditResolver, logger: logger)
    {
        _logger = logger ?? NullLogger<UserRepository>.Instance;
    }

    // Inherit all basic CRUD: CreateAsync, RetrieveAsync, UpdateAsync, DeleteAsync
    
    // Add custom business methods
    public async Task<User?> GetByEmailAsync(string email)
    {
        var sc = Context.CreateSqlContainer();
        var emailParam = sc.CreateDbParameter("email", DbType.String, email);
        sc.AddParameter(emailParam);
        
        sc.Query.Append($"SELECT * FROM {sc.WrapObjectName(TableName)} ")
                .Append($"WHERE {sc.WrapObjectName("Email")} = {sc.MakeParameterName(emailParam)}");

        await using var reader = await sc.ExecuteReaderAsync();
        return await reader.ReadAsync() ? await MapFromReaderAsync(reader) : null;
    }

    public async Task<IReadOnlyList<User>> GetActiveUsersAsync()
    {
        var sc = Context.CreateSqlContainer();
        sc.Query.Append($"SELECT * FROM {sc.WrapObjectName(TableName)} ")
                .Append($"WHERE {sc.WrapObjectName("IsActive")} = 1 ")
                .Append($"ORDER BY {sc.WrapObjectName("Name")}");

        return await ExecuteQueryAsync(sc);
    }

    public async Task<bool> EmailExistsAsync(string email, Guid? excludeUserId = null)
    {
        var sc = Context.CreateSqlContainer();
        var emailParam = sc.CreateDbParameter("email", DbType.String, email);
        sc.AddParameter(emailParam);

        sc.Query.Append($"SELECT COUNT(1) FROM {sc.WrapObjectName(TableName)} ")
                .Append($"WHERE {sc.WrapObjectName("Email")} = {sc.MakeParameterName(emailParam)}");

        if (excludeUserId.HasValue)
        {
            var idParam = sc.CreateDbParameter("excludeId", DbType.Guid, excludeUserId.Value);
            sc.AddParameter(idParam);
            sc.Query.Append($" AND {sc.WrapObjectName(IdColumn.ColumnName)} != {sc.MakeParameterName(idParam)}");
        }

        var count = await sc.ExecuteScalarAsync<int>();
        return count > 0;
    }
}
</pre>

== Advanced Repository with Business Logic ==

<pre>
public class OrderRepository : EntityHelper<Order, int>
{
    private readonly ILogger<OrderRepository> _logger;

    public OrderRepository(IDatabaseContext context, ILogger<OrderRepository> logger) 
        : base(context, logger: logger)
    {
        _logger = logger;
    }

    public async Task<Order> CreateOrderWithItemsAsync(Order order, IReadOnlyList<OrderItem> items)
    {
        // Use transaction for atomicity
        await using var tx = await Context.BeginTransactionAsync();
        try
        {
            // Create order
            var createdOrder = await CreateAsync(order);

            // Create order items
            var itemHelper = new EntityHelper<OrderItem, int>(tx);
            foreach (var item in items)
            {
                item.OrderId = createdOrder.OrderId;
                await itemHelper.CreateAsync(item);
            }

            await tx.CommitAsync();
            return createdOrder;
        }
        catch
        {
            // Transaction auto-rolls back on dispose
            throw;
        }
    }

    public async Task<IReadOnlyList<Order>> GetOrdersByDateRangeAsync(
        DateTime startDate, 
        DateTime endDate, 
        OrderStatus? status = null)
    {
        var sc = Context.CreateSqlContainer();
        
        var startParam = sc.CreateDbParameter("startDate", DbType.DateTime, startDate);
        var endParam = sc.CreateDbParameter("endDate", DbType.DateTime, endDate);
        sc.AddParameter(startParam);
        sc.AddParameter(endParam);

        sc.Query.Append($"SELECT * FROM {sc.WrapObjectName(TableName)} ")
                .Append($"WHERE {sc.WrapObjectName("OrderDate")} >= {sc.MakeParameterName(startParam)} ")
                .Append($"AND {sc.WrapObjectName("OrderDate")} <= {sc.MakeParameterName(endParam)}");

        if (status.HasValue)
        {
            var statusParam = sc.CreateDbParameter("status", DbType.Int32, (int)status.Value);
            sc.AddParameter(statusParam);
            sc.Query.Append($" AND {sc.WrapObjectName("Status")} = {sc.MakeParameterName(statusParam)}");
        }

        sc.Query.Append($" ORDER BY {sc.WrapObjectName("OrderDate")} DESC");

        return await ExecuteQueryAsync(sc);
    }

    public async Task<decimal> GetTotalRevenueAsync(DateTime startDate, DateTime endDate)
    {
        var sc = Context.CreateSqlContainer();
        
        var startParam = sc.CreateDbParameter("startDate", DbType.DateTime, startDate);
        var endParam = sc.CreateDbParameter("endDate", DbType.DateTime, endDate);
        sc.AddParameter(startParam);
        sc.AddParameter(endParam);

        sc.Query.Append($"SELECT COALESCE(SUM({sc.WrapObjectName("Total")}), 0) ")
                .Append($"FROM {sc.WrapObjectName(TableName)} ")
                .Append($"WHERE {sc.WrapObjectName("OrderDate")} >= {sc.MakeParameterName(startParam)} ")
                .Append($"AND {sc.WrapObjectName("OrderDate")} <= {sc.MakeParameterName(endParam)} ")
                .Append($"AND {sc.WrapObjectName("Status")} != {(int)OrderStatus.Cancelled}");

        return await sc.ExecuteScalarAsync<decimal>();
    }
}
</pre>

== Repository with Complex Queries ==

<pre>
public class ProductRepository : EntityHelper<Product, int>
{
    public ProductRepository(IDatabaseContext context) : base(context) { }

    public async Task<PagedResult<Product>> SearchProductsAsync(
        ProductSearchCriteria criteria, 
        int page = 1, 
        int pageSize = 20)
    {
        // Build dynamic WHERE clause
        var whereClause = new StringBuilder();
        var parameters = new List<DbParameter>();

        if (!string.IsNullOrWhiteSpace(criteria.Name))
        {
            var nameParam = Context.CreateDbParameter("name", DbType.String, $"%{criteria.Name}%");
            parameters.Add(nameParam);
            whereClause.Append($"{Context.WrapObjectName("Name")} LIKE {Context.MakeParameterName(nameParam)}");
        }

        if (criteria.CategoryId.HasValue)
        {
            var categoryParam = Context.CreateDbParameter("categoryId", DbType.Int32, criteria.CategoryId.Value);
            parameters.Add(categoryParam);
            
            if (whereClause.Length > 0) whereClause.Append(" AND ");
            whereClause.Append($"{Context.WrapObjectName("CategoryId")} = {Context.MakeParameterName(categoryParam)}");
        }

        if (criteria.MinPrice.HasValue)
        {
            var minPriceParam = Context.CreateDbParameter("minPrice", DbType.Decimal, criteria.MinPrice.Value);
            parameters.Add(minPriceParam);
            
            if (whereClause.Length > 0) whereClause.Append(" AND ");
            whereClause.Append($"{Context.WrapObjectName("Price")} >= {Context.MakeParameterName(minPriceParam)}");
        }

        // Get total count
        var countSc = Context.CreateSqlContainer();
        foreach (var param in parameters)
        {
            countSc.AddParameter(param);
        }
        countSc.Query.Append($"SELECT COUNT(*) FROM {Context.WrapObjectName(TableName)}");
        if (whereClause.Length > 0)
        {
            countSc.Query.Append(" WHERE ").Append(whereClause);
        }

        var totalCount = await countSc.ExecuteScalarAsync<int>();

        // Get paged results
        var dataSc = Context.CreateSqlContainer();
        foreach (var param in parameters)
        {
            dataSc.AddParameter(param);
        }
        
        dataSc.Query.Append($"SELECT * FROM {Context.WrapObjectName(TableName)}");
        if (whereClause.Length > 0)
        {
            dataSc.Query.Append(" WHERE ").Append(whereClause);
        }
        
        dataSc.Query.Append($" ORDER BY {Context.WrapObjectName("Name")}");
        
        // Add pagination (database-specific)
        if (Context.Product == SupportedDatabase.SqlServer)
        {
            var offsetParam = dataSc.CreateDbParameter("offset", DbType.Int32, (page - 1) * pageSize);
            var limitParam = dataSc.CreateDbParameter("limit", DbType.Int32, pageSize);
            dataSc.AddParameter(offsetParam);
            dataSc.AddParameter(limitParam);
            dataSc.Query.Append($" OFFSET {dataSc.MakeParameterName(offsetParam)} ROWS FETCH NEXT {dataSc.MakeParameterName(limitParam)} ROWS ONLY");
        }

        var products = await ExecuteQueryAsync(dataSc);

        return new PagedResult<Product>
        {
            Items = products,
            TotalCount = totalCount,
            Page = page,
            PageSize = pageSize,
            TotalPages = (int)Math.Ceiling((double)totalCount / pageSize)
        };
    }
}

public class ProductSearchCriteria
{
    public string? Name { get; set; }
    public int? CategoryId { get; set; }
    public decimal? MinPrice { get; set; }
    public decimal? MaxPrice { get; set; }
}

public class PagedResult<T>
{
    public IReadOnlyList<T> Items { get; set; } = new List<T>();
    public int TotalCount { get; set; }
    public int Page { get; set; }
    public int PageSize { get; set; }
    public int TotalPages { get; set; }
}
</pre>

== Repository with Stored Procedures ==

<pre>
public class ReportRepository : EntityHelper<ReportData, int>
{
    public ReportRepository(IDatabaseContext context) : base(context) { }

    public async Task<IReadOnlyList<SalesReportItem>> GetSalesReportAsync(
        DateTime startDate, 
        DateTime endDate)
    {
        var sc = Context.CreateSqlContainer("sp_GetSalesReport");
        sc.CommandType = CommandType.StoredProcedure;

        var startParam = sc.CreateDbParameter("StartDate", DbType.DateTime, startDate);
        var endParam = sc.CreateDbParameter("EndDate", DbType.DateTime, endDate);
        sc.AddParameter(startParam);
        sc.AddParameter(endParam);

        await using var reader = await sc.ExecuteReaderAsync();
        var results = new List<SalesReportItem>();

        while (await reader.ReadAsync())
        {
            results.Add(new SalesReportItem
            {
                ProductName = reader.GetString("ProductName"),
                CategoryName = reader.GetString("CategoryName"),
                TotalQuantity = reader.GetInt32("TotalQuantity"),
                TotalRevenue = reader.GetDecimal("TotalRevenue"),
                AveragePrice = reader.GetDecimal("AveragePrice")
            });
        }

        return results;
    }
}
</pre>

== Repository with Bulk Operations ==

<pre>
public class UserRepository : EntityHelper<User, Guid>
{
    public UserRepository(IDatabaseContext context) : base(context) { }

    public async Task<int> BulkUpdateStatusAsync(IReadOnlyList<Guid> userIds, UserStatus status)
    {
        // Handle parameter limits
        const int chunkSize = 1000; // Well under SQL Server's 2100 parameter limit
        var totalUpdated = 0;

        var chunks = userIds.Chunk(chunkSize);
        foreach (var chunk in chunks)
        {
            var sc = Context.CreateSqlContainer();
            var statusParam = sc.CreateDbParameter("status", DbType.Int32, (int)status);
            sc.AddParameter(statusParam);

            sc.Query.Append($"UPDATE {sc.WrapObjectName(TableName)} ")
                    .Append($"SET {sc.WrapObjectName("Status")} = {sc.MakeParameterName(statusParam)} ")
                    .Append($"WHERE {sc.WrapObjectName(IdColumn.ColumnName)} IN (");

            for (int i = 0; i < chunk.Count(); i++)
            {
                if (i > 0) sc.Query.Append(", ");
                
                var idParam = sc.CreateDbParameter($"id{i}", DbType.Guid, chunk.ElementAt(i));
                sc.AddParameter(idParam);
                sc.Query.Append(sc.MakeParameterName(idParam));
            }

            sc.Query.Append(")");
            totalUpdated += await sc.ExecuteNonQueryAsync();
        }

        return totalUpdated;
    }

    public async Task BulkInsertUsersAsync(IReadOnlyList<User> users)
    {
        // Use transaction for atomicity
        await using var tx = await Context.BeginTransactionAsync();
        try
        {
            foreach (var user in users)
            {
                await CreateAsync(user);
            }
            await tx.CommitAsync();
        }
        catch
        {
            // Auto-rollback on dispose
            throw;
        }
    }
}
</pre>

== Generic Repository Base Class ==

<pre>
public abstract class BaseRepository<TEntity, TId> : EntityHelper<TEntity, TId> 
    where TEntity : class, new()
{
    protected ILogger Logger { get; }

    protected BaseRepository(
        IDatabaseContext context, 
        ILogger logger,
        IAuditValueResolver? auditResolver = null) 
        : base(context, auditResolver, logger: logger)
    {
        Logger = logger;
    }

    public virtual async Task<TEntity?> GetByIdOrDefaultAsync(TId id)
    {
        try
        {
            return await RetrieveAsync(id);
        }
        catch (Exception ex)
        {
            Logger.LogWarning(ex, "Failed to retrieve {EntityType} with ID {Id}", typeof(TEntity).Name, id);
            return null;
        }
    }

    public virtual async Task<bool> ExistsAsync(TId id)
    {
        var sc = Context.CreateSqlContainer();
        var idParam = sc.CreateDbParameter("id", IdColumn.DbType, id);
        sc.AddParameter(idParam);

        sc.Query.Append($"SELECT COUNT(1) FROM {sc.WrapObjectName(TableName)} ")
                .Append($"WHERE {sc.WrapObjectName(IdColumn.ColumnName)} = {sc.MakeParameterName(idParam)}");

        var count = await sc.ExecuteScalarAsync<int>();
        return count > 0;
    }

    protected async Task<IReadOnlyList<TEntity>> ExecuteQueryAsync(ISqlContainer sqlContainer)
    {
        await using var reader = await sqlContainer.ExecuteReaderAsync();
        var results = new List<TEntity>();

        while (await reader.ReadAsync())
        {
            results.Add(await MapFromReaderAsync(reader));
        }

        return results;
    }

    protected async Task<TEntity?> ExecuteSingleAsync(ISqlContainer sqlContainer)
    {
        await using var reader = await sqlContainer.ExecuteReaderAsync();
        return await reader.ReadAsync() ? await MapFromReaderAsync(reader) : null;
    }
}

// Concrete repository
public class ProductRepository : BaseRepository<Product, int>
{
    public ProductRepository(IDatabaseContext context, ILogger<ProductRepository> logger)
        : base(context, logger) { }

    public async Task<Product?> GetBySkuAsync(string sku)
    {
        var sc = Context.CreateSqlContainer();
        var skuParam = sc.CreateDbParameter("sku", DbType.String, sku);
        sc.AddParameter(skuParam);

        sc.Query.Append($"SELECT * FROM {sc.WrapObjectName(TableName)} ")
                .Append($"WHERE {sc.WrapObjectName("SKU")} = {sc.MakeParameterName(skuParam)}");

        return await ExecuteSingleAsync(sc);
    }
}
</pre>

== Testing Extended Repositories ==

<pre>
public class UserRepositoryTests
{
    private readonly IDatabaseContext _context;
    private readonly UserRepository _repository;

    public UserRepositoryTests()
    {
        // Setup in-memory SQLite for testing
        var config = new DatabaseContextConfiguration
        {
            ConnectionString = "Data Source=:memory:",
            DbMode = DbMode.SingleConnection,
            ReadWriteMode = ReadWriteMode.ReadWrite
        };

        var typeMap = new TypeMapRegistry();
        typeMap.Register<User>();

        _context = new DatabaseContext(config, SqliteFactory.Instance, NullLoggerFactory.Instance, typeMap);
        _repository = new UserRepository(_context, NullLogger<UserRepository>.Instance);
    }

    [Fact]
    public async Task GetByEmailAsync_ExistingUser_ReturnsUser()
    {
        // Arrange
        var user = new User
        {
            UserId = Guid.NewGuid(),
            Email = "test@example.com",
            Name = "Test User"
        };
        
        await _repository.CreateAsync(user);

        // Act
        var result = await _repository.GetByEmailAsync("test@example.com");

        // Assert
        Assert.NotNull(result);
        Assert.Equal(user.Email, result.Email);
        Assert.Equal(user.Name, result.Name);
    }

    [Fact]
    public async Task EmailExistsAsync_ExistingEmail_ReturnsTrue()
    {
        // Arrange
        var user = new User
        {
            UserId = Guid.NewGuid(),
            Email = "test@example.com",
            Name = "Test User"
        };
        
        await _repository.CreateAsync(user);

        // Act
        var exists = await _repository.EmailExistsAsync("test@example.com");

        // Assert
        Assert.True(exists);
    }
}
</pre>

== Best Practices ==

* **Keep repositories focused** - One repository per aggregate root
* **Use transactions** for multi-step operations
* **Handle parameter limits** when building dynamic queries
* **Leverage inheritance** - Extend EntityHelper, don't wrap it
* **Use the built-in tools** - WrapObjectName, parameter creation, etc.
* **Add business validation** in repository methods
* **Log important operations** for debugging and monitoring
* **Test with in-memory databases** for fast unit tests

== Related Pages ==

* [[EntityHelper|EntityHelper<TEntity, TRowID>]] - Base functionality
* [[SqlContainer]] - SQL building and execution
* [[Transactions]] - Transaction management
* [[Testing]] - Testing strategies
* [[Performance Best Practices]] - Optimization tips