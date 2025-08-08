# CLAUDE.md

This file provides comprehensive guidance to Claude Code when working with C# .NET code in this repository.

## Core Development Philosophy

### KISS (Keep It Simple, Stupid)

Simplicity should be a key goal in design. Choose straightforward solutions over complex ones whenever possible. Simple solutions are easier to understand, maintain, and debug.

### YAGNI (You Aren't Gonna Need It)

Avoid building functionality on speculation. Implement features only when they are needed, not when you anticipate they might be useful in the future.

### SOLID Principles

- **Single Responsibility**: Each class and method should have one clear purpose.
- **Open/Closed**: Software entities should be open for extension but closed for modification.
- **Liskov Substitution**: Derived classes must be substitutable for their base classes.
- **Interface Segregation**: Clients should not depend on interfaces they don't use.
- **Dependency Inversion**: High-level modules should not depend on low-level modules. Both should depend on abstractions.

### Additional Principles

- **Fail Fast**: Check for potential errors early and throw exceptions immediately when issues occur.
- **Composition over Inheritance**: Prefer composition to create flexible, maintainable code.

## 🧱 Code Structure & Modularity

### File and Class Limits

- **Never create a file longer than 500 lines of code**. If approaching this limit, refactor by splitting into smaller classes or modules.
- **Methods should be under 50 lines** with a single, clear responsibility.
- **Classes should be under 200 lines** and represent a single concept or entity.
- **Organize code into clearly separated projects and namespaces**, grouped by feature or responsibility.
- **Line length should be max 120 characters** (configured in .editorconfig).

### Solution Architecture

Follow Clean Architecture with vertical slice organization:

```
src/
├── YourApp.sln
├── Directory.Build.props
├── .editorconfig
├── global.json
│
├── YourApp.Api/                    # Presentation Layer
│   ├── Controllers/
│   ├── Middleware/
│   ├── Models/                     # DTOs, ViewModels
│   ├── Program.cs
│   ├── appsettings.json
│   └── YourApp.Api.csproj
│
├── YourApp.Application/            # Application Layer
│   ├── Common/
│   │   ├── Interfaces/
│   │   ├── Models/
│   │   └── Behaviors/
│   ├── Features/
│   │   ├── Users/
│   │   │   ├── Commands/
│   │   │   ├── Queries/
│   │   │   └── Models/
│   │   └── Products/
│   │       ├── Commands/
│   │       ├── Queries/
│   │       └── Models/
│   └── YourApp.Application.csproj
│
├── YourApp.Domain/                 # Domain Layer
│   ├── Entities/
│   ├── ValueObjects/
│   ├── Interfaces/
│   ├── Events/
│   └── YourApp.Domain.csproj
│
├── YourApp.Infrastructure/         # Infrastructure Layer
│   ├── Data/
│   │   ├── Contexts/
│   │   ├── Configurations/
│   │   └── Repositories/
│   ├── Services/
│   ├── External/
│   └── YourApp.Infrastructure.csproj
│
└── tests/
    ├── YourApp.UnitTests/
    │   ├── Application/
    │   ├── Domain/
    │   └── YourApp.UnitTests.csproj
    ├── YourApp.IntegrationTests/
    │   ├── Api/
    │   ├── Infrastructure/
    │   └── YourApp.IntegrationTests.csproj
    └── YourApp.TestUtilities/
        ├── Builders/
        ├── Fixtures/
        └── YourApp.TestUtilities.csproj
```

## 🛠️ Development Environment

### .NET SDK and Package Management

This project uses the latest .NET LTS version for optimal performance and long-term support.

```bash
# Check .NET version
dotnet --version

# Restore packages
dotnet restore

# Build solution
dotnet build

# Run specific project
dotnet run --project src/YourApp.Api

# Add package to specific project
dotnet add src/YourApp.Api package Microsoft.Extensions.Logging

# Remove package
dotnet remove src/YourApp.Api package PackageName

# List packages
dotnet list package

# Update packages
dotnet list package --outdated
dotnet add package PackageName --version x.x.x
```

### Development Commands

```bash
# Run all tests
dotnet test

# Run tests with coverage
dotnet test --collect:"XPlat Code Coverage" --results-directory ./TestResults

# Run specific test project
dotnet test tests/YourApp.UnitTests

# Run tests with filter
dotnet test --filter "FullyQualifiedName~UserService"

# Format code
dotnet format

# Check for format issues
dotnet format --verify-no-changes

# Create migration (Entity Framework)
dotnet ef migrations add InitialCreate --project src/YourApp.Infrastructure

# Update database
dotnet ef database update --project src/YourApp.Infrastructure
```

## 📋 Style & Conventions

### C# Style Guide

- **Follow Microsoft's C# Coding Conventions**
- **Use .editorconfig** for consistent formatting across the team
- **Line length: 120 characters**
- **Use PascalCase** for public members, classes, methods, properties
- **Use camelCase** for private fields, local variables, parameters
- **Use UPPER_CASE** for constants
- **Always use explicit access modifiers**

### Example .editorconfig

```ini
root = true

[*]
charset = utf-8
end_of_line = crlf
insert_final_newline = true
indent_style = space
trim_trailing_whitespace = true

[*.{cs,vb}]
indent_size = 4
max_line_length = 120

# C# formatting rules
dotnet_sort_system_directives_first = true
dotnet_separate_import_directive_groups = false

csharp_new_line_before_open_brace = all
csharp_new_line_before_else = true
csharp_new_line_before_catch = true
csharp_new_line_before_finally = true

# Naming conventions
dotnet_naming_rule.interfaces_should_be_prefixed_with_i.severity = warning
dotnet_naming_rule.interfaces_should_be_prefixed_with_i.symbols = interface
dotnet_naming_rule.interfaces_should_be_prefixed_with_i.style = prefix_interface_with_i

dotnet_naming_style.prefix_interface_with_i.required_prefix = I
dotnet_naming_style.prefix_interface_with_i.capitalization = pascal_case

dotnet_naming_symbols.interface.applicable_kinds = interface
```

### XML Documentation Standards

Use XML documentation for all public APIs:

```csharp
/// <summary>
/// Calculates the discounted price for a product.
/// </summary>
/// <param name="price">Original price of the product</param>
/// <param name="discountPercent">Discount percentage (0-100)</param>
/// <param name="minAmount">Minimum allowed final price</param>
/// <returns>Final price after applying discount</returns>
/// <exception cref="ArgumentOutOfRangeException">
/// Thrown when discountPercent is not between 0 and 100, or when final price would be below minAmount
/// </exception>
/// <example>
/// <code>
/// var finalPrice = CalculateDiscount(100m, 20, 0.01m);
/// // Returns: 80.00m
/// </code>
/// </example>
public decimal CalculateDiscount(decimal price, float discountPercent, decimal minAmount = 0.01m)
{
    if (discountPercent < 0 || discountPercent > 100)
        throw new ArgumentOutOfRangeException(nameof(discountPercent), "Discount percent must be between 0 and 100");

    var discountAmount = price * (decimal)(discountPercent / 100);
    var finalPrice = price - discountAmount;

    if (finalPrice < minAmount)
        throw new ArgumentOutOfRangeException(nameof(minAmount), 
            $"Final price {finalPrice:C} would be below minimum amount {minAmount:C}");

    return finalPrice;
}
```

### Naming Conventions

- **Classes/Interfaces**: `PascalCase` (Interface names prefixed with `I`)
- **Methods/Properties**: `PascalCase`
- **Fields (private)**: `_camelCase` with underscore prefix
- **Parameters/Local variables**: `camelCase`
- **Constants**: `PascalCase` or `UPPER_CASE`
- **Enums**: `PascalCase` for enum and values

## 🧪 Testing Strategy

### Test-Driven Development (TDD)

1. **Write the test first** - Define expected behavior before implementation
2. **Watch it fail** - Ensure the test actually tests something
3. **Write minimal code** - Just enough to make the test pass
4. **Refactor** - Improve code while keeping tests green
5. **Repeat** - One test at a time

### Testing Frameworks and Tools

- **xUnit**: Primary testing framework
- **FluentAssertions**: More readable assertions
- **NSubstitute**: Mocking framework
- **AutoFixture**: Test data generation
- **Testcontainers**: Integration testing with real databases

### Testing Best Practices

```csharp
using Xunit;
using FluentAssertions;
using NSubstitute;
using AutoFixture;

public class UserServiceTests
{
    private readonly IFixture _fixture;
    private readonly IUserRepository _userRepository;
    private readonly IEmailService _emailService;
    private readonly UserService _sut; // System Under Test

    public UserServiceTests()
    {
        _fixture = new Fixture();
        _userRepository = Substitute.For<IUserRepository>();
        _emailService = Substitute.For<IEmailService>();
        _sut = new UserService(_userRepository, _emailService);
    }

    [Fact]
    public async Task CreateUserAsync_WithValidData_ShouldCreateUser()
    {
        // Arrange
        var createUserRequest = _fixture.Create<CreateUserRequest>();
        var expectedUser = _fixture.Build<User>()
            .With(u => u.Email, createUserRequest.Email)
            .Create();

        _userRepository.CreateAsync(Arg.Any<User>())
            .Returns(expectedUser);

        // Act
        var result = await _sut.CreateUserAsync(createUserRequest);

        // Assert
        result.Should().BeEquivalentTo(expectedUser);
        await _userRepository.Received(1).CreateAsync(Arg.Any<User>());
        await _emailService.Received(1).SendWelcomeEmailAsync(expectedUser.Email);
    }

    [Theory]
    [InlineData("")]
    [InlineData("   ")]
    [InlineData("invalid-email")]
    public async Task CreateUserAsync_WithInvalidEmail_ShouldThrowValidationException(string invalidEmail)
    {
        // Arrange
        var createUserRequest = _fixture.Build<CreateUserRequest>()
            .With(r => r.Email, invalidEmail)
            .Create();

        // Act & Assert
        var exception = await _sut.Invoking(s => s.CreateUserAsync(createUserRequest))
            .Should().ThrowAsync<ValidationException>();

        exception.Which.Message.Should().Contain("Invalid email format");
    }
}
```

### Integration Testing Example

```csharp
using Microsoft.AspNetCore.Mvc.Testing;
using Microsoft.Extensions.DependencyInjection;
using Testcontainers.PostgreSql;
using Xunit;

public class UsersControllerIntegrationTests : IAsyncLifetime
{
    private readonly WebApplicationFactory<Program> _factory;
    private readonly PostgreSqlContainer _dbContainer;
    private readonly HttpClient _client;

    public UsersControllerIntegrationTests()
    {
        _dbContainer = new PostgreSqlBuilder()
            .WithDatabase("testdb")
            .WithUsername("testuser")
            .WithPassword("testpass")
            .Build();

        _factory = new WebApplicationFactory<Program>()
            .WithWebHostBuilder(builder =>
            {
                builder.ConfigureServices(services =>
                {
                    // Replace real database with test container
                    services.Configure<DatabaseOptions>(options =>
                    {
                        options.ConnectionString = _dbContainer.GetConnectionString();
                    });
                });
            });

        _client = _factory.CreateClient();
    }

    public async Task InitializeAsync()
    {
        await _dbContainer.StartAsync();
        
        // Run migrations
        using var scope = _factory.Services.CreateScope();
        var dbContext = scope.ServiceProvider.GetRequiredService<ApplicationDbContext>();
        await dbContext.Database.MigrateAsync();
    }

    public async Task DisposeAsync()
    {
        await _dbContainer.StopAsync();
        _factory.Dispose();
    }

    [Fact]
    public async Task GetUsers_ShouldReturnUsers()
    {
        // Arrange & Act
        var response = await _client.GetAsync("/api/users");

        // Assert
        response.Should().BeSuccessful();
        var users = await response.Content.ReadFromJsonAsync<List<UserDto>>();
        users.Should().NotBeNull();
    }
}
```

## 🚨 Error Handling

### Exception Best Practices

```csharp
// Create domain-specific exceptions
public class PaymentException : Exception
{
    public PaymentException(string message) : base(message) { }
    public PaymentException(string message, Exception innerException) : base(message, innerException) { }
}

public class InsufficientFundsException : PaymentException
{
    public decimal Required { get; }
    public decimal Available { get; }

    public InsufficientFundsException(decimal required, decimal available)
        : base($"Insufficient funds: required {required:C}, available {available:C}")
    {
        Required = required;
        Available = available;
    }
}

// Global exception handling middleware
public class ExceptionHandlingMiddleware
{
    private readonly RequestDelegate _next;
    private readonly ILogger<ExceptionHandlingMiddleware> _logger;

    public ExceptionHandlingMiddleware(RequestDelegate next, ILogger<ExceptionHandlingMiddleware> logger)
    {
        _next = next;
        _logger = logger;
    }

    public async Task InvokeAsync(HttpContext context)
    {
        try
        {
            await _next(context);
        }
        catch (Exception ex)
        {
            _logger.LogError(ex, "An unhandled exception occurred");
            await HandleExceptionAsync(context, ex);
        }
    }

    private static async Task HandleExceptionAsync(HttpContext context, Exception exception)
    {
        var response = context.Response;
        response.ContentType = "application/json";

        var result = exception switch
        {
            ValidationException => new { error = "Validation failed", details = exception.Message },
            InsufficientFundsException => new { error = "Insufficient funds", details = exception.Message },
            NotFoundException => new { error = "Resource not found", details = exception.Message },
            _ => new { error = "An error occurred", details = "Internal server error" }
        };

        response.StatusCode = exception switch
        {
            ValidationException => StatusCodes.Status400BadRequest,
            NotFoundException => StatusCodes.Status404NotFound,
            InsufficientFundsException => StatusCodes.Status402PaymentRequired,
            _ => StatusCodes.Status500InternalServerError
        };

        await response.WriteAsync(JsonSerializer.Serialize(result));
    }
}
```

### Result Pattern Implementation

```csharp
public record Result<T>
{
    public bool IsSuccess { get; init; }
    public T? Value { get; init; }
    public string? Error { get; init; }

    public static Result<T> Success(T value) => new() { IsSuccess = true, Value = value };
    public static Result<T> Failure(string error) => new() { IsSuccess = false, Error = error };
}

// Usage example
public async Task<Result<User>> GetUserAsync(int userId)
{
    try
    {
        var user = await _userRepository.GetByIdAsync(userId);
        return user == null 
            ? Result<User>.Failure("User not found") 
            : Result<User>.Success(user);
    }
    catch (Exception ex)
    {
        _logger.LogError(ex, "Error retrieving user {UserId}", userId);
        return Result<User>.Failure("An error occurred while retrieving user");
    }
}
```

## 🔧 Configuration Management

### Configuration with Options Pattern

```csharp
// Configuration classes
public class DatabaseOptions
{
    public const string SectionName = "Database";
    
    public string ConnectionString { get; set; } = string.Empty;
    public int CommandTimeout { get; set; } = 30;
    public bool EnableRetryOnFailure { get; set; } = true;
}

public class JwtOptions
{
    public const string SectionName = "Jwt";
    
    public string SecretKey { get; set; } = string.Empty;
    public string Issuer { get; set; } = string.Empty;
    public string Audience { get; set; } = string.Empty;
    public int ExpirationMinutes { get; set; } = 60;
}

// Registration in Program.cs
builder.Services.Configure<DatabaseOptions>(
    builder.Configuration.GetSection(DatabaseOptions.SectionName));

builder.Services.Configure<JwtOptions>(
    builder.Configuration.GetSection(JwtOptions.SectionName));

// Usage in services
public class UserService
{
    private readonly DatabaseOptions _databaseOptions;
    private readonly JwtOptions _jwtOptions;

    public UserService(IOptions<DatabaseOptions> databaseOptions, IOptions<JwtOptions> jwtOptions)
    {
        _databaseOptions = databaseOptions.Value;
        _jwtOptions = jwtOptions.Value;
    }
}
```

### appsettings.json Structure

```json
{
  "Database": {
    "ConnectionString": "Server=localhost;Database=YourApp;Trusted_Connection=true;",
    "CommandTimeout": 30,
    "EnableRetryOnFailure": true
  },
  "Jwt": {
    "SecretKey": "your-super-secret-key-here",
    "Issuer": "YourApp",
    "Audience": "YourApp.Users",
    "ExpirationMinutes": 60
  },
  "Logging": {
    "LogLevel": {
      "Default": "Information",
      "Microsoft.AspNetCore": "Warning",
      "Microsoft.EntityFrameworkCore": "Warning"
    }
  },
  "AllowedHosts": "*"
}
```

## 🏗️ Data Models and Validation

### Domain Entities with FluentValidation

```csharp
// Domain Entity
public class Product
{
    public int Id { get; private set; }
    public string Name { get; private set; } = string.Empty;
    public string? Description { get; private set; }
    public decimal Price { get; private set; }
    public string Category { get; private set; } = string.Empty;
    public List<string> Tags { get; private set; } = new();
    public DateTime CreatedAt { get; private set; }
    public DateTime UpdatedAt { get; private set; }
    public bool IsActive { get; private set; } = true;

    private Product() { } // EF Core

    public Product(string name, decimal price, string category)
    {
        Name = name;
        Price = price;
        Category = category;
        CreatedAt = DateTime.UtcNow;
        UpdatedAt = DateTime.UtcNow;
    }

    public void UpdatePrice(decimal newPrice)
    {
        if (newPrice <= 0)
            throw new ArgumentException("Price must be greater than zero");
            
        Price = newPrice;
        UpdatedAt = DateTime.UtcNow;
    }
}

// DTOs
public record CreateProductRequest(
    string Name,
    string? Description,
    decimal Price,
    string Category,
    List<string> Tags);

public record UpdateProductRequest(
    string? Name,
    string? Description,
    decimal? Price,
    string? Category,
    List<string>? Tags);

public record ProductDto(
    int Id,
    string Name,
    string? Description,
    decimal Price,
    string Category,
    List<string> Tags,
    DateTime CreatedAt,
    DateTime UpdatedAt,
    bool IsActive);

// FluentValidation Validators
public class CreateProductRequestValidator : AbstractValidator<CreateProductRequest>
{
    public CreateProductRequestValidator()
    {
        RuleFor(x => x.Name)
            .NotEmpty()
            .MaximumLength(255);

        RuleFor(x => x.Price)
            .GreaterThan(0)
            .LessThanOrEqualTo(1_000_000)
            .ScalePrecision(2, 10);

        RuleFor(x => x.Category)
            .NotEmpty()
            .MaximumLength(100);

        RuleFor(x => x.Tags)
            .Must(tags => tags.Count <= 10)
            .WithMessage("Maximum 10 tags allowed");
    }
}
```

## 🔄 Git Workflow

### Branch Strategy

- `main` - Production-ready code (protected)
- `develop` - Integration branch for features
- `feature/*` - New features
- `fix/*` - Bug fixes
- `docs/*` - Documentation updates
- `refactor/*` - Code refactoring
- `test/*` - Test additions or fixes

### Commit Message Format

Never include "claude code" or "written by claude code" in commit messages

```
<type>(<scope>): <subject>

<body>

<footer>
```

Types: feat, fix, docs, style, refactor, test, chore

Example:
```
feat(auth): add two-factor authentication

- Implement TOTP generation and validation
- Add QR code generation for authenticator apps  
- Update user entity with 2FA properties

Closes #123
```

## 🗄️ Database Design with Entity Framework Core

### Entity-Specific Primary Keys and Conventions

All database entities use entity-specific primary keys for clarity:

```csharp
// Domain Entities
public class Session
{
    public Guid SessionId { get; set; } // Primary key
    public Guid UserId { get; set; } // Foreign key
    public DateTime CreatedAt { get; set; }
    public DateTime ExpiresAt { get; set; }
    public bool IsActive { get; set; }
    
    // Navigation properties
    public User User { get; set; } = null!;
}

public class User
{
    public Guid UserId { get; set; } // Primary key
    public string Email { get; set; } = string.Empty;
    public string FirstName { get; set; } = string.Empty;
    public string LastName { get; set; } = string.Empty;
    public DateTime CreatedAt { get; set; }
    public DateTime UpdatedAt { get; set; }
    public bool IsActive { get; set; }
    
    // Navigation properties
    public ICollection<Session> Sessions { get; set; } = new List<Session>();
}
```

### Entity Framework Configuration

```csharp
public class ApplicationDbContext : DbContext
{
    public ApplicationDbContext(DbContextOptions<ApplicationDbContext> options) : base(options) { }

    public DbSet<User> Users { get; set; } = null!;
    public DbSet<Session> Sessions { get; set; } = null!;

    protected override void OnModelCreating(ModelBuilder modelBuilder)
    {
        modelBuilder.ApplyConfigurationsFromAssembly(typeof(ApplicationDbContext).Assembly);
        base.OnModelCreating(modelBuilder);
    }
}

// Entity configurations
public class UserConfiguration : IEntityTypeConfiguration<User>
{
    public void Configure(EntityTypeBuilder<User> builder)
    {
        builder.HasKey(u => u.UserId);
        
        builder.Property(u => u.Email)
            .IsRequired()
            .HasMaxLength(255);
            
        builder.HasIndex(u => u.Email)
            .IsUnique();
            
        builder.Property(u => u.FirstName)
            .IsRequired()
            .HasMaxLength(100);
            
        builder.Property(u => u.LastName)
            .IsRequired()
            .HasMaxLength(100);
            
        builder.Property(u => u.CreatedAt)
            .IsRequired();
            
        builder.Property(u => u.UpdatedAt)
            .IsRequired();
    }
}
```

### Repository Pattern with Generic Base

```csharp
public interface IRepository<T> where T : class
{
    Task<T?> GetByIdAsync<TId>(TId id, CancellationToken cancellationToken = default);
    Task<List<T>> GetAllAsync(CancellationToken cancellationToken = default);
    Task<T> CreateAsync(T entity, CancellationToken cancellationToken = default);
    Task<T> UpdateAsync(T entity, CancellationToken cancellationToken = default);
    Task DeleteAsync<TId>(TId id, CancellationToken cancellationToken = default);
}

public class Repository<T> : IRepository<T> where T : class
{
    protected readonly ApplicationDbContext _context;
    protected readonly DbSet<T> _dbSet;

    public Repository(ApplicationDbContext context)
    {
        _context = context;
        _dbSet = context.Set<T>();
    }

    public virtual async Task<T?> GetByIdAsync<TId>(TId id, CancellationToken cancellationToken = default)
    {
        return await _dbSet.FindAsync(new object[] { id! }, cancellationToken);
    }

    public virtual async Task<List<T>> GetAllAsync(CancellationToken cancellationToken = default)
    {
        return await _dbSet.ToListAsync(cancellationToken);
    }

    public virtual async Task<T> CreateAsync(T entity, CancellationToken cancellationToken = default)
    {
        _dbSet.Add(entity);
        await _context.SaveChangesAsync(cancellationToken);
        return entity;
    }

    public virtual async Task<T> UpdateAsync(T entity, CancellationToken cancellationToken = default)
    {
        _dbSet.Update(entity);
        await _context.SaveChangesAsync(cancellationToken);
        return entity;
    }

    public virtual async Task DeleteAsync<TId>(TId id, CancellationToken cancellationToken = default)
    {
        var entity = await GetByIdAsync(id, cancellationToken);
        if (entity != null)
        {
            _dbSet.Remove(entity);
            await _context.SaveChangesAsync(cancellationToken);
        }
    }
}

// Specific repositories
public interface IUserRepository : IRepository<User>
{
    Task<User?> GetByEmailAsync(string email, CancellationToken cancellationToken = default);
}

public class UserRepository : Repository<User>, IUserRepository
{
    public UserRepository(ApplicationDbContext context) : base(context) { }

    public async Task<User?> GetByEmailAsync(string email, CancellationToken cancellationToken = default)
    {
        return await _dbSet.FirstOrDefaultAsync(u => u.Email == email, cancellationToken);
    }
}
```

## 📡 API Design with Minimal APIs and Controllers

### RESTful API Standards

```csharp
// Controller approach
[ApiController]
[Route("api/v1/[controller]")]
public class UsersController : ControllerBase
{
    private readonly IUserService _userService;

    public UsersController(IUserService userService)
    {
        _userService = userService;
    }

    /// <summary>
    /// Get user by ID
    /// </summary>
    /// <param name="userId">User identifier</param>
    /// <returns>User details</returns>
    [HttpGet("{userId:guid}")]
    [ProducesResponseType<UserDto>(StatusCodes.Status200OK)]
    [ProducesResponseType(StatusCodes.Status404NotFound)]
    public async Task<ActionResult<UserDto>> GetUser(Guid userId)
    {
        var result = await _userService.GetUserAsync(userId);
        
        return result.IsSuccess 
            ? Ok(result.Value) 
            : NotFound(result.Error);
    }

    /// <summary>
    /// Create a new user
    /// </summary>
    /// <param name="request">User creation request</param>
    /// <returns>Created user</returns>
    [HttpPost]
    [ProducesResponseType<UserDto>(StatusCodes.Status201Created)]
    [ProducesResponseType(StatusCodes.Status400BadRequest)]
    public async Task<ActionResult<UserDto>> CreateUser(CreateUserRequest request)
    {
        var result = await _userService.CreateUserAsync(request);
        
        return result.IsSuccess 
            ? CreatedAtAction(nameof(GetUser), new { userId = result.Value!.UserId }, result.Value)
            : BadRequest(result.Error);
    }
}

// Minimal API approach (alternative)
public static class UserEndpoints
{
    public static void MapUserEndpoints(this IEndpointRouteBuilder endpoints)
    {
        var group = endpoints.MapGroup("/api/v1/users")
            .WithTags("Users")
            .WithOpenApi();

        group.MapGet("/{userId:guid}", GetUser)
            .WithName("GetUser")
            .WithSummary("Get user by ID")
            .Produces<UserDto>(StatusCodes.Status200OK)
            .Produces(StatusCodes.Status404NotFound);

        group.MapPost("/", CreateUser)
            .WithName("CreateUser")
            .WithSummary("Create a new user")
            .Produces<UserDto>(StatusCodes.Status201Created)
            .Produces(StatusCodes.Status400BadRequest);
    }

    private static async Task<IResult> GetUser(Guid userId, IUserService userService)
    {
        var result = await userService.GetUserAsync(userId);
        return result.IsSuccess ? Results.Ok(result.Value) : Results.NotFound(result.Error);
    }

    private static async Task<IResult> CreateUser(CreateUserRequest request, IUserService userService)
    {
        var result = await userService.CreateUserAsync(request);
        return result.IsSuccess 
            ? Results.CreatedAtRoute("GetUser", new { userId = result.Value!.UserId }, result.Value)
            : Results.BadRequest(result.Error);
    }
}
```

## 📝 Documentation Standards

### Code Documentation

- Every public class, method, and property should have XML documentation
- Complex business logic should have inline comments with `// Reason:` prefix
- Keep README.md updated with setup instructions and architecture overview
- Maintain CHANGELOG.md for version history
- Use OpenAPI/Swagger for API documentation

### API Documentation with Swagger

```csharp
// Program.cs
builder.Services.AddEndpointsApiExplorer();
builder.Services.AddSwaggerGen(c =>
{
    c.SwaggerDoc("v1", new OpenApiInfo
    {
        Title = "YourApp API",
        Version = "v1",
        Description = "API for YourApp application",
        Contact = new OpenApiContact
        {
            Name = "Development Team",
            Email = "dev@yourapp.com"
        }
    });

    // Include XML comments
    var xmlFile = $"{Assembly.GetExecutingAssembly().GetName().Name}.xml";
    var xmlPath = Path.Combine(AppContext.BaseDirectory, xmlFile);
    c.IncludeXmlComments(xmlPath);

    // Add JWT authentication
    c.AddSecurityDefinition("Bearer", new OpenApiSecurityScheme
    {
        Description = "JWT Authorization header using the Bearer scheme",
        Name = "Authorization",
        In = ParameterLocation.Header,
        Type = SecuritySchemeType.ApiKey,
        Scheme = "Bearer"
    });

    c.AddSecurityRequirement(new OpenApiSecurityRequirement
    {
        {
            new OpenApiSecurityScheme
            {
                Reference = new OpenApiReference
                {
                    Type = ReferenceType.SecurityScheme,
                    Id = "Bearer"
                }
            },
            Array.Empty<string>()
        }
    });
});

var app = builder.Build();

if (app.Environment.IsDevelopment())
{
    app.UseSwagger();
    app.UseSwaggerUI(c =>
    {
        c.SwaggerEndpoint("/swagger/v1/swagger.json", "YourApp API V1");
        c.RoutePrefix = string.Empty; // Serve at root
    });
}
```

## 🚀 Performance Considerations

### Optimization Guidelines

- **Profile before optimizing** - use dotMemory, PerfView, or Application Insights
- **Use async/await properly** - avoid blocking on async code
- **Implement caching strategies** - in-memory, distributed, or HTTP caching
- **Use IAsyncEnumerable** for streaming large datasets
- **Consider parallel processing** with Task.Parallel or PLINQ
- **Optimize Entity Framework queries** - use projections, avoid N+1 problems

### Example Optimizations

```csharp
// Memory-efficient streaming with IAsyncEnumerable
public async IAsyncEnumerable<ProductDto> GetProductsStreamAsync(
    [EnumeratorCancellation] CancellationToken cancellationToken = default)
{
    await foreach (var product in _context.Products.AsAsyncEnumerable().WithCancellation(cancellationToken))
    {
        yield return new ProductDto(
            product.Id,
            product.Name,
            product.Description,
            product.Price,
            product.Category,
            product.Tags,
            product.CreatedAt,
            product.UpdatedAt,
            product.IsActive
        );
    }
}

// Caching with IMemoryCache
public class CachedUserService : IUserService
{
    private readonly IUserService _userService;
    private readonly IMemoryCache _cache;
    private readonly TimeSpan _cacheDuration = TimeSpan.FromMinutes(15);

    public CachedUserService(IUserService userService, IMemoryCache cache)
    {
        _userService = userService;
        _cache = cache;
    }

    public async Task<Result<UserDto>> GetUserAsync(Guid userId)
    {
        var cacheKey = $"user:{userId}";
        
        if (_cache.TryGetValue(cacheKey, out UserDto? cachedUser))
        {
            return Result<UserDto>.Success(cachedUser!);
        }

        var result = await _userService.GetUserAsync(userId);
        
        if (result.IsSuccess)
        {
            _cache.Set(cacheKey, result.Value, _cacheDuration);
        }

        return result;
    }
}

// Optimized Entity Framework queries
public async Task<List<UserWithOrdersDto>> GetUsersWithRecentOrdersAsync(
    int days = 30, 
    CancellationToken cancellationToken = default)
{
    var cutoffDate = DateTime.UtcNow.AddDays(-days);

    return await _context.Users
        .Where(u => u.IsActive)
        .Select(u => new UserWithOrdersDto
        {
            UserId = u.UserId,
            Email = u.Email,
            FullName = $"{u.FirstName} {u.LastName}",
            RecentOrdersCount = u.Orders.Count(o => o.CreatedAt >= cutoffDate),
            TotalOrderValue = u.Orders
                .Where(o => o.CreatedAt >= cutoffDate)
                .Sum(o => o.TotalAmount)
        })
        .ToListAsync(cancellationToken);
}
```

## 🛡️ Security Best Practices

### Security Implementation

```csharp
// JWT Authentication Configuration
public static class AuthenticationExtensions
{
    public static IServiceCollection AddJwtAuthentication(
        this IServiceCollection services, 
        IConfiguration configuration)
    {
        var jwtOptions = configuration.GetSection(JwtOptions.SectionName).Get<JwtOptions>()
            ?? throw new InvalidOperationException("JWT configuration is missing");

        services.AddAuthentication(JwtBearerDefaults.AuthenticationScheme)
            .AddJwtBearer(options =>
            {
                options.TokenValidationParameters = new TokenValidationParameters
                {
                    ValidateIssuer = true,
                    ValidateAudience = true,
                    ValidateLifetime = true,
                    ValidateIssuerSigningKey = true,
                    ValidIssuer = jwtOptions.Issuer,
                    ValidAudience = jwtOptions.Audience,
                    IssuerSigningKey = new SymmetricSecurityKey(
                        Encoding.UTF8.GetBytes(jwtOptions.SecretKey)),
                    ClockSkew = TimeSpan.Zero
                };
            });

        return services;
    }
}

// Password Hashing Service
public interface IPasswordHasher
{
    string HashPassword(string password);
    bool VerifyPassword(string password, string hashedPassword);
}

public class PasswordHasher : IPasswordHasher
{
    private const int SaltSize = 16;
    private const int HashSize = 32;
    private const int Iterations = 100000;

    public string HashPassword(string password)
    {
        using var rng = RandomNumberGenerator.Create();
        var salt = new byte[SaltSize];
        rng.GetBytes(salt);

        using var pbkdf2 = new Rfc2898DeriveBytes(password, salt, Iterations, HashAlgorithmName.SHA256);
        var hash = pbkdf2.GetBytes(HashSize);

        var combined = new byte[SaltSize + HashSize];
        Buffer.BlockCopy(salt, 0, combined, 0, SaltSize);
        Buffer.BlockCopy(hash, 0, combined, SaltSize, HashSize);

        return Convert.ToBase64String(combined);
    }

    public bool VerifyPassword(string password, string hashedPassword)
    {
        var combined = Convert.FromBase64String(hashedPassword);
        var salt = new byte[SaltSize];
        var hash = new byte[HashSize];

        Buffer.BlockCopy(combined, 0, salt, 0, SaltSize);
        Buffer.BlockCopy(combined, SaltSize, hash, 0, HashSize);

        using var pbkdf2 = new Rfc2898DeriveBytes(password, salt, Iterations, HashAlgorithmName.SHA256);
        var testHash = pbkdf2.GetBytes(HashSize);

        return CryptographicOperations.FixedTimeEquals(hash, testHash);
    }
}

// Rate Limiting
public class RateLimitingMiddleware
{
    private readonly RequestDelegate _next;
    private readonly IMemoryCache _cache;
    private readonly RateLimitOptions _options;

    public RateLimitingMiddleware(
        RequestDelegate next, 
        IMemoryCache cache, 
        IOptions<RateLimitOptions> options)
    {
        _next = next;
        _cache = cache;
        _options = options.Value;
    }

    public async Task InvokeAsync(HttpContext context)
    {
        var clientId = GetClientIdentifier(context);
        var key = $"rate_limit:{clientId}";

        if (_cache.TryGetValue(key, out int requestCount))
        {
            if (requestCount >= _options.MaxRequests)
            {
                context.Response.StatusCode = StatusCodes.Status429TooManyRequests;
                await context.Response.WriteAsync("Rate limit exceeded");
                return;
            }

            _cache.Set(key, requestCount + 1, _options.Window);
        }
        else
        {
            _cache.Set(key, 1, _options.Window);
        }

        await _next(context);
    }

    private static string GetClientIdentifier(HttpContext context)
    {
        return context.Connection.RemoteIpAddress?.ToString() ?? "unknown";
    }
}

public class RateLimitOptions
{
    public int MaxRequests { get; set; } = 100;
    public TimeSpan Window { get; set; } = TimeSpan.FromMinutes(1);
}
```

## 🔍 Logging and Monitoring

### Structured Logging with Serilog

```csharp
// Program.cs
using Serilog;
using Serilog.Events;

Log.Logger = new LoggerConfiguration()
    .MinimumLevel.Information()
    .MinimumLevel.Override("Microsoft", LogEventLevel.Warning)
    .MinimumLevel.Override("Microsoft.EntityFrameworkCore", LogEventLevel.Warning)
    .Enrich.FromLogContext()
    .Enrich.WithProperty("Application", "YourApp")
    .WriteTo.Console(outputTemplate: 
        "[{Timestamp:HH:mm:ss} {Level:u3}] {Message:lj} {Properties:j}{NewLine}{Exception}")
    .WriteTo.File("logs/log-.txt", 
        rollingInterval: RollingInterval.Day,
        outputTemplate: "{Timestamp:yyyy-MM-dd HH:mm:ss.fff zzz} [{Level:u3}] {Message:lj} {Properties:j}{NewLine}{Exception}")
    .CreateLogger();

var builder = WebApplication.CreateBuilder(args);
builder.Host.UseSerilog();

// Usage in services
public class UserService
{
    private readonly ILogger<UserService> _logger;

    public UserService(ILogger<UserService> logger)
    {
        _logger = logger;
    }

    public async Task<Result<UserDto>> CreateUserAsync(CreateUserRequest request)
    {
        using var activity = _logger.BeginScope(new Dictionary<string, object>
        {
            ["UserId"] = Guid.NewGuid(),
            ["Email"] = request.Email,
            ["Operation"] = "CreateUser"
        });

        _logger.LogInformation("Creating user with email {Email}", request.Email);

        try
        {
            // Implementation
            var user = new User(request.Email, request.FirstName, request.LastName);
            await _userRepository.CreateAsync(user);

            _logger.LogInformation("Successfully created user {UserId}", user.UserId);
            
            return Result<UserDto>.Success(MapToDto(user));
        }
        catch (Exception ex)
        {
            _logger.LogError(ex, "Failed to create user with email {Email}", request.Email);
            return Result<UserDto>.Failure("Failed to create user");
        }
    }
}
```

### Health Checks

```csharp
// Health check configuration
builder.Services.AddHealthChecks()
    .AddDbContext<ApplicationDbContext>()
    .AddRedis(builder.Configuration.GetConnectionString("Redis")!)
    .AddCheck("external-api", () =>
    {
        // Custom health check logic
        return HealthCheckResult.Healthy("External API is responding");
    });

// Custom health check
public class DatabaseHealthCheck : IHealthCheck
{
    private readonly ApplicationDbContext _context;

    public DatabaseHealthCheck(ApplicationDbContext context)
    {
        _context = context;
    }

    public async Task<HealthCheckResult> CheckHealthAsync(
        HealthCheckContext context, 
        CancellationToken cancellationToken = default)
    {
        try
        {
            await _context.Database.CanConnectAsync(cancellationToken);
            return HealthCheckResult.Healthy("Database is accessible");
        }
        catch (Exception ex)
        {
            return HealthCheckResult.Unhealthy("Database is not accessible", ex);
        }
    }
}

// Register in Program.cs
builder.Services.AddHealthChecks()
    .AddCheck<DatabaseHealthCheck>("database");

var app = builder.Build();

app.MapHealthChecks("/health", new HealthCheckOptions
{
    ResponseWriter = UIResponseWriter.WriteHealthCheckUIResponse
});
```

## 📊 Background Services and Hosting

### Background Services

```csharp
public class EmailProcessingService : BackgroundService
{
    private readonly IServiceScopeFactory _scopeFactory;
    private readonly ILogger<EmailProcessingService> _logger;

    public EmailProcessingService(
        IServiceScopeFactory scopeFactory,
        ILogger<EmailProcessingService> logger)
    {
        _scopeFactory = scopeFactory;
        _logger = logger;
    }

    protected override async Task ExecuteAsync(CancellationToken stoppingToken)
    {
        _logger.LogInformation("Email processing service started");

        while (!stoppingToken.IsCancellationRequested)
        {
            try
            {
                await ProcessPendingEmails(stoppingToken);
                await Task.Delay(TimeSpan.FromMinutes(1), stoppingToken);
            }
            catch (OperationCanceledException)
            {
                // Expected when service is stopping
                break;
            }
            catch (Exception ex)
            {
                _logger.LogError(ex, "Error in email processing service");
                await Task.Delay(TimeSpan.FromMinutes(5), stoppingToken);
            }
        }

        _logger.LogInformation("Email processing service stopped");
    }

    private async Task ProcessPendingEmails(CancellationToken cancellationToken)
    {
        using var scope = _scopeFactory.CreateScope();
        var emailService = scope.ServiceProvider.GetRequiredService<IEmailService>();
        
        // Process emails logic
        await emailService.ProcessPendingEmailsAsync(cancellationToken);
    }
}

// Register in Program.cs
builder.Services.AddHostedService<EmailProcessingService>();
```

## 📚 Project Structure Best Practices

### Directory.Build.props

```xml
<Project>
  <PropertyGroup>
    <TargetFramework>net8.0</TargetFramework>
    <Nullable>enable</Nullable>
    <TreatWarningsAsErrors>true</TreatWarningsAsErrors>
    <ImplicitUsings>enable</ImplicitUsings>
    <GenerateDocumentationFile>true</GenerateDocumentationFile>
  </PropertyGroup>

  <ItemGroup>
    <PackageReference Include="Microsoft.Extensions.Logging" Version="8.0.0" />
    <PackageReference Include="Microsoft.Extensions.DependencyInjection" Version="8.0.0" />
  </ItemGroup>

  <ItemGroup>
    <Using Include="System" />
    <Using Include="System.Collections.Generic" />
    <Using Include="System.Linq" />
    <Using Include="System.Threading" />
    <Using Include="System.Threading.Tasks" />
    <Using Include="Microsoft.Extensions.Logging" />
  </ItemGroup>
</Project>
```

### global.json

```json
{
  "sdk": {
    "version": "8.0.100",
    "rollForward": "latestFeature"
  },
  "msbuild-sdks": {
    "Microsoft.Build.CentralPackageVersions": "2.1.3"
  }
}
```

## 🧪 Advanced Testing Patterns

### Test Utilities and Builders

```csharp
// Test data builders
public class UserBuilder
{
    private User _user;

    public UserBuilder()
    {
        _user = new User("test@example.com", "Test", "User");
    }

    public UserBuilder WithEmail(string email)
    {
        _user = new User(email, _user.FirstName, _user.LastName);
        return this;
    }

    public UserBuilder WithName(string firstName, string lastName)
    {
        _user = new User(_user.Email, firstName, lastName);
        return this;
    }

    public User Build() => _user;
}

// Test fixtures
public class DatabaseFixture : IAsyncLifetime
{
    public ApplicationDbContext Context { get; private set; } = null!;
    
    public async Task InitializeAsync()
    {
        var options = new DbContextOptionsBuilder<ApplicationDbContext>()
            .UseInMemoryDatabase(databaseName: Guid.NewGuid().ToString())
            .Options;

        Context = new ApplicationDbContext(options);
        await Context.Database.EnsureCreatedAsync();
    }

    public async Task DisposeAsync()
    {
        await Context.DisposeAsync();
    }
}

// Usage in tests
public class UserServiceTests : IClassFixture<DatabaseFixture>
{
    private readonly DatabaseFixture _fixture;
    private readonly UserService _sut;

    public UserServiceTests(DatabaseFixture fixture)
    {
        _fixture = fixture;
        var userRepository = new UserRepository(_fixture.Context);
        _sut = new UserService(userRepository, Substitute.For<ILogger<UserService>>());
    }

    [Fact]
    public async Task CreateUser_WithValidData_ShouldCreateUser()
    {
        // Arrange
        var user = new UserBuilder()
            .WithEmail("test@example.com")
            .WithName("John", "Doe")
            .Build();

        // Act & Assert
        var result = await _sut.CreateUserAsync(new CreateUserRequest(
            user.Email, 
            user.FirstName, 
            user.LastName));

        result.IsSuccess.Should().BeTrue();
        result.Value.Should().NotBeNull();
    }
}
```

## 🚀 Deployment and DevOps

### Docker Configuration

```dockerfile
# Dockerfile
FROM mcr.microsoft.com/dotnet/aspnet:8.0 AS base
WORKDIR /app
EXPOSE 8080

FROM mcr.microsoft.com/dotnet/sdk:8.0 AS build
WORKDIR /src
COPY ["src/YourApp.Api/YourApp.Api.csproj", "src/YourApp.Api/"]
COPY ["src/YourApp.Application/YourApp.Application.csproj", "src/YourApp.Application/"]
COPY ["src/YourApp.Domain/YourApp.Domain.csproj", "src/YourApp.Domain/"]
COPY ["src/YourApp.Infrastructure/YourApp.Infrastructure.csproj", "src/YourApp.Infrastructure/"]
RUN dotnet restore "src/YourApp.Api/YourApp.Api.csproj"

COPY . .
WORKDIR "/src/src/YourApp.Api"
RUN dotnet build "YourApp.Api.csproj" -c Release -o /app/build

FROM build AS publish
RUN dotnet publish "YourApp.Api.csproj" -c Release -o /app/publish /p:UseAppHost=false

FROM base AS final
WORKDIR /app
COPY --from=publish /app/publish .
ENTRYPOINT ["dotnet", "YourApp.Api.dll"]
```

### GitHub Actions CI/CD

```yaml
# .github/workflows/ci-cd.yml
name: CI/CD Pipeline

on:
  push:
    branches: [ main, develop ]
  pull_request:
    branches: [ main ]

jobs:
  test:
    runs-on: ubuntu-latest
    
    steps:
    - uses: actions/checkout@v4
    
    - name: Setup .NET
      uses: actions/setup-dotnet@v4
      with:
        dotnet-version: '8.0.x'
    
    - name: Restore dependencies
      run: dotnet restore
    
    - name: Build
      run: dotnet build --no-restore --configuration Release
    
    - name: Test
      run: dotnet test --no-build --configuration Release --collect:"XPlat Code Coverage"
    
    - name: Upload coverage reports
      uses: codecov/codecov-action@v3
      with:
        files: ./TestResults/*/coverage.cobertura.xml

  deploy:
    needs: test
    runs-on: ubuntu-latest
    if: github.ref == 'refs/heads/main'
    
    steps:
    - uses: actions/checkout@v4
    
    - name: Build and push Docker image
      uses: docker/build-push-action@v5
      with:
        push: true
        tags: yourregistry/yourapp:${{ github.sha }}
```

### Azure DevOps Pipeline

```yaml
# azure-pipelines.yml
trigger:
  branches:
    include:
    - main
    - develop

pool:
  vmImage: 'ubuntu-latest'

variables:
  buildConfiguration: 'Release'
  dotNetFramework: 'net8.0'
  dotNetVersion: '8.0.x'

stages:
- stage: Build
  displayName: 'Build and Test'
  jobs:
  - job: Build
    steps:
    - task: UseDotNet@2
      inputs:
        version: $(dotNetVersion)
        includePreviewVersions: false
      displayName: 'Use .NET SDK $(dotNetVersion)'

    - task: DotNetCoreCLI@2
      inputs:
        command: 'restore'
        projects: '**/*.csproj'
      displayName: 'Restore packages'

    - task: DotNetCoreCLI@2
      inputs:
        command: 'build'
        projects: '**/*.csproj'
        arguments: '--configuration $(buildConfiguration) --no-restore'
      displayName: 'Build projects'

    - task: DotNetCoreCLI@2
      inputs:
        command: 'test'
        projects: '**/tests/**/*.csproj'
        arguments: '--configuration $(buildConfiguration) --no-build --collect:"XPlat Code Coverage"'
        publishTestResults: true
      displayName: 'Run tests'

    - task: PublishCodeCoverageResults@1
      inputs:
        codeCoverageTool: 'Cobertura'
        summaryFileLocation: '$(Agent.TempDirectory)/**/coverage.cobertura.xml'
      displayName: 'Publish code coverage'

- stage: Deploy
  displayName: 'Deploy to Production'
  condition: and(succeeded(), eq(variables['Build.SourceBranch'], 'refs/heads/main'))
  jobs:
  - deployment: Deploy
    environment: 'production'
    strategy:
      runOnce:
        deploy:
          steps:
          - task: Docker@2
            inputs:
              containerRegistry: 'dockerHub'
              repository: 'yourapp'
              command: 'buildAndPush'
              Dockerfile: '**/Dockerfile'
              tags: '$(Build.BuildNumber)'
```

## 🔍 Debugging Tools

### Debugging Configuration

```csharp
// Program.cs for development
if (app.Environment.IsDevelopment())
{
    app.UseDeveloperExceptionPage();
    app.UseSwagger();
    app.UseSwaggerUI();
    
    // Add detailed error pages
    app.UseDatabaseErrorPage();
}

// Custom debugging middleware
public class RequestResponseLoggingMiddleware
{
    private readonly RequestDelegate _next;
    private readonly ILogger<RequestResponseLoggingMiddleware> _logger;

    public RequestResponseLoggingMiddleware(
        RequestDelegate next, 
        ILogger<RequestResponseLoggingMiddleware> logger)
    {
        _next = next;
        _logger = logger;
    }

    public async Task InvokeAsync(HttpContext context)
    {
        // Log request
        if (_logger.IsEnabled(LogLevel.Debug))
        {
            var requestBody = await ReadRequestBodyAsync(context.Request);
            _logger.LogDebug("HTTP {Method} {Path} Request: {RequestBody}", 
                context.Request.Method, 
                context.Request.Path, 
                requestBody);
        }

        // Capture response
        var originalBodyStream = context.Response.Body;
        using var responseBody = new MemoryStream();
        context.Response.Body = responseBody;

        await _next(context);

        if (_logger.IsEnabled(LogLevel.Debug))
        {
            var response = await ReadResponseBodyAsync(context.Response);
            _logger.LogDebug("HTTP {Method} {Path} Response: {StatusCode} {ResponseBody}", 
                context.Request.Method, 
                context.Request.Path, 
                context.Response.StatusCode,
                response);
        }

        await responseBody.CopyToAsync(originalBodyStream);
    }

    private static async Task<string> ReadRequestBodyAsync(HttpRequest request)
    {
        request.EnableBuffering();
        var body = await new StreamReader(request.Body).ReadToEndAsync();
        request.Body.Position = 0;
        return body;
    }

    private static async Task<string> ReadResponseBodyAsync(HttpResponse response)
    {
        response.Body.Seek(0, SeekOrigin.Begin);
        var body = await new StreamReader(response.Body).ReadToEndAsync();
        response.Body.Seek(0, SeekOrigin.Begin);
        return body;
    }
}
```

### Performance Profiling

```csharp
// MiniProfiler setup for development
public static class MiniProfilerExtensions
{
    public static IServiceCollection AddMiniProfilerServices(this IServiceCollection services)
    {
        services.AddMiniProfiler(options =>
        {
            options.RouteBasePath = "/profiler";
            options.PopupRenderPosition = StackExchange.Profiling.RenderPosition.BottomLeft;
            options.PopupShowTimeWithChildren = true;
        }).AddEntityFramework();

        return services;
    }
}

// Usage in controllers
public class UsersController : ControllerBase
{
    public async Task<ActionResult<UserDto>> GetUser(Guid userId)
    {
        using (MiniProfiler.Current.Step("GetUser"))
        {
            var result = await _userService.GetUserAsync(userId);
            return result.IsSuccess ? Ok(result.Value) : NotFound(result.Error);
        }
    }
}
```

## 📊 Monitoring and Observability

### Application Insights Integration

```csharp
// Program.cs
builder.Services.AddApplicationInsightsTelemetry(builder.Configuration);

// Custom telemetry
public class TelemetryService
{
    private readonly TelemetryClient _telemetryClient;

    public TelemetryService(TelemetryClient telemetryClient)
    {
        _telemetryClient = telemetryClient;
    }

    public void TrackUserAction(string action, string userId, Dictionary<string, string>? properties = null)
    {
        var telemetryProperties = new Dictionary<string, string>
        {
            ["UserId"] = userId,
            ["Action"] = action
        };

        if (properties != null)
        {
            foreach (var prop in properties)
            {
                telemetryProperties[prop.Key] = prop.Value;
            }
        }

        _telemetryClient.TrackEvent("UserAction", telemetryProperties);
    }

    public void TrackPerformance(string operationName, TimeSpan duration, bool success = true)
    {
        _telemetryClient.TrackDependency("Operation", operationName, 
            DateTime.UtcNow.Subtract(duration), duration, success);
    }
}
```

### Metrics Collection

```csharp
// Custom metrics
public class MetricsService
{
    private readonly ILogger<MetricsService> _logger;
    private readonly Counter<int> _userRegistrations;
    private readonly Histogram<double> _requestDuration;

    public MetricsService(ILogger<MetricsService> logger, IMeterFactory meterFactory)
    {
        _logger = logger;
        var meter = meterFactory.Create("YourApp");
        
        _userRegistrations = meter.CreateCounter<int>("user_registrations_total", 
            description: "Total number of user registrations");
        
        _requestDuration = meter.CreateHistogram<double>("request_duration_seconds", 
            description: "Request duration in seconds");
    }

    public void IncrementUserRegistrations(string source = "direct")
    {
        _userRegistrations.Add(1, new KeyValuePair<string, object?>("source", source));
        _logger.LogInformation("User registration metric incremented for source: {Source}", source);
    }

    public void RecordRequestDuration(double durationSeconds, string endpoint)
    {
        _requestDuration.Record(durationSeconds, 
            new KeyValuePair<string, object?>("endpoint", endpoint));
    }
}
```

## 🔧 Development Tools Setup

### Visual Studio / VS Code Extensions

**Essential Extensions:**
- **C# Dev Kit** (VS Code)
- **GitLens** - Git supercharged
- **SonarLint** - Code quality and security
- **REST Client** - API testing
- **Thunder Client** - Alternative API testing
- **Error Lens** - Inline error highlighting
- **Bracket Pair Colorizer** - Better bracket matching
- **Auto Rename Tag** - Rename paired tags
- **Path Intellisense** - Autocomplete filenames

### Recommended NuGet Packages by Category

#### **Core Framework**
```xml
<PackageReference Include="Microsoft.AspNetCore.OpenApi" Version="8.0.0" />
<PackageReference Include="Microsoft.EntityFrameworkCore.SqlServer" Version="8.0.0" />
<PackageReference Include="Microsoft.EntityFrameworkCore.Design" Version="8.0.0" />
<PackageReference Include="Microsoft.Extensions.Caching.Memory" Version="8.0.0" />
<PackageReference Include="Microsoft.Extensions.Caching.StackExchangeRedis" Version="8.0.0" />
```

#### **Authentication & Security**
```xml
<PackageReference Include="Microsoft.AspNetCore.Authentication.JwtBearer" Version="8.0.0" />
<PackageReference Include="Microsoft.AspNetCore.Identity.EntityFrameworkCore" Version="8.0.0" />
<PackageReference Include="System.IdentityModel.Tokens.Jwt" Version="7.0.0" />
```

#### **Validation & Mapping**
```xml
<PackageReference Include="FluentValidation.AspNetCore" Version="11.3.0" />
<PackageReference Include="AutoMapper" Version="12.0.1" />
<PackageReference Include="AutoMapper.Extensions.Microsoft.DependencyInjection" Version="12.0.1" />
```

#### **Logging & Monitoring**
```xml
<PackageReference Include="Serilog.AspNetCore" Version="8.0.0" />
<PackageReference Include="Serilog.Sinks.Console" Version="5.0.0" />
<PackageReference Include="Serilog.Sinks.File" Version="5.0.0" />
<PackageReference Include="Microsoft.ApplicationInsights.AspNetCore" Version="2.21.0" />
```

#### **Testing**
```xml
<PackageReference Include="Microsoft.NET.Test.Sdk" Version="17.8.0" />
<PackageReference Include="xunit" Version="2.6.1" />
<PackageReference Include="xunit.runner.visualstudio" Version="2.5.3" />
<PackageReference Include="FluentAssertions" Version="6.12.0" />
<PackageReference Include="NSubstitute" Version="5.1.0" />
<PackageReference Include="AutoFixture" Version="4.18.0" />
<PackageReference Include="Testcontainers" Version="3.6.0" />
<PackageReference Include="Microsoft.AspNetCore.Mvc.Testing" Version="8.0.0" />
<PackageReference Include="Microsoft.EntityFrameworkCore.InMemory" Version="8.0.0" />
```

## 🏗️ Advanced Patterns and Practices

### CQRS with MediatR Implementation

```csharp
// Command/Query separation
public record CreateUserCommand(string Email, string FirstName, string LastName) : IRequest<Result<UserDto>>;

public record GetUserQuery(Guid UserId) : IRequest<Result<UserDto>>;

// Command Handler
public class CreateUserCommandHandler : IRequestHandler<CreateUserCommand, Result<UserDto>>
{
    private readonly IUserRepository _userRepository;
    private readonly IValidator<CreateUserCommand> _validator;
    private readonly ILogger<CreateUserCommandHandler> _logger;

    public CreateUserCommandHandler(
        IUserRepository userRepository,
        IValidator<CreateUserCommand> validator,
        ILogger<CreateUserCommandHandler> logger)
    {
        _userRepository = userRepository;
        _validator = validator;
        _logger = logger;
    }

    public async Task<Result<UserDto>> Handle(CreateUserCommand request, CancellationToken cancellationToken)
    {
        var validationResult = await _validator.ValidateAsync(request, cancellationToken);
        if (!validationResult.IsValid)
        {
            var errors = string.Join(", ", validationResult.Errors.Select(e => e.ErrorMessage));
            return Result<UserDto>.Failure(errors);
        }

        var user = new User(request.Email, request.FirstName, request.LastName);
        
        try
        {
            await _userRepository.CreateAsync(user, cancellationToken);
            _logger.LogInformation("Created user {UserId} with email {Email}", user.UserId, user.Email);
            
            return Result<UserDto>.Success(MapToDto(user));
        }
        catch (Exception ex)
        {
            _logger.LogError(ex, "Failed to create user with email {Email}", request.Email);
            return Result<UserDto>.Failure("Failed to create user");
        }
    }

    private static UserDto MapToDto(User user) => new(
        user.UserId,
        user.Email,
        user.FirstName,
        user.LastName,
        user.CreatedAt,
        user.UpdatedAt,
        user.IsActive);
}

// Query Handler
public class GetUserQueryHandler : IRequestHandler<GetUserQuery, Result<UserDto>>
{
    private readonly IUserRepository _userRepository;
    private readonly ILogger<GetUserQueryHandler> _logger;

    public GetUserQueryHandler(IUserRepository userRepository, ILogger<GetUserQueryHandler> logger)
    {
        _userRepository = userRepository;
        _logger = logger;
    }

    public async Task<Result<UserDto>> Handle(GetUserQuery request, CancellationToken cancellationToken)
    {
        try
        {
            var user = await _userRepository.GetByIdAsync(request.UserId, cancellationToken);
            
            if (user == null)
            {
                _logger.LogWarning("User {UserId} not found", request.UserId);
                return Result<UserDto>.Failure("User not found");
            }

            var userDto = new UserDto(
                user.UserId,
                user.Email,
                user.FirstName,
                user.LastName,
                user.CreatedAt,
                user.UpdatedAt,
                user.IsActive);

            return Result<UserDto>.Success(userDto);
        }
        catch (Exception ex)
        {
            _logger.LogError(ex, "Error retrieving user {UserId}", request.UserId);
            return Result<UserDto>.Failure("Error retrieving user");
        }
    }
}

// Controller using MediatR
[ApiController]
[Route("api/v1/[controller]")]
public class UsersController : ControllerBase
{
    private readonly IMediator _mediator;

    public UsersController(IMediator mediator)
    {
        _mediator = mediator;
    }

    [HttpGet("{userId:guid}")]
    public async Task<ActionResult<UserDto>> GetUser(Guid userId)
    {
        var result = await _mediator.Send(new GetUserQuery(userId));
        return result.IsSuccess ? Ok(result.Value) : NotFound(result.Error);
    }

    [HttpPost]
    public async Task<ActionResult<UserDto>> CreateUser(CreateUserCommand command)
    {
        var result = await _mediator.Send(command);
        return result.IsSuccess 
            ? CreatedAtAction(nameof(GetUser), new { userId = result.Value!.UserId }, result.Value)
            : BadRequest(result.Error);
    }
}
```

### Domain Events Pattern

```csharp
// Domain event base
public abstract record DomainEvent(Guid Id, DateTime OccurredOn) : INotification
{
    protected DomainEvent() : this(Guid.NewGuid(), DateTime.UtcNow) { }
}

// Specific domain event
public record UserCreatedEvent(Guid UserId, string Email, string FullName) : DomainEvent;

// Domain entity with events
public class User
{
    private readonly List<DomainEvent> _domainEvents = new();

    public Guid UserId { get; private set; }
    public string Email { get; private set; }
    public string FirstName { get; private set; }
    public string LastName { get; private set; }
    public DateTime CreatedAt { get; private set; }
    public DateTime UpdatedAt { get; private set; }
    public bool IsActive { get; private set; } = true;

    public IReadOnlyList<DomainEvent> DomainEvents => _domainEvents.AsReadOnly();

    private User() { } // EF Core

    public User(string email, string firstName, string lastName)
    {
        UserId = Guid.NewGuid();
        Email = email;
        FirstName = firstName;
        LastName = lastName;
        CreatedAt = DateTime.UtcNow;
        UpdatedAt = DateTime.UtcNow;

        // Raise domain event
        _domainEvents.Add(new UserCreatedEvent(UserId, Email, $"{FirstName} {LastName}"));
    }

    public void ClearDomainEvents()
    {
        _domainEvents.Clear();
    }
}

// Domain event handler
public class UserCreatedEventHandler : INotificationHandler<UserCreatedEvent>
{
    private readonly IEmailService _emailService;
    private readonly ILogger<UserCreatedEventHandler> _logger;

    public UserCreatedEventHandler(IEmailService emailService, ILogger<UserCreatedEventHandler> logger)
    {
        _emailService = emailService;
        _logger = logger;
    }

    public async Task Handle(UserCreatedEvent notification, CancellationToken cancellationToken)
    {
        _logger.LogInformation("Handling UserCreatedEvent for user {UserId}", notification.UserId);

        try
        {
            await _emailService.SendWelcomeEmailAsync(notification.Email, notification.FullName, cancellationToken);
            _logger.LogInformation("Welcome email sent to {Email}", notification.Email);
        }
        catch (Exception ex)
        {
            _logger.LogError(ex, "Failed to send welcome email to {Email}", notification.Email);
        }
    }
}

// DbContext with domain events
public class ApplicationDbContext : DbContext
{
    private readonly IMediator _mediator;

    public ApplicationDbContext(DbContextOptions<ApplicationDbContext> options, IMediator mediator) 
        : base(options)
    {
        _mediator = mediator;
    }

    public DbSet<User> Users { get; set; } = null!;

    public override async Task<int> SaveChangesAsync(CancellationToken cancellationToken = default)
    {
        // Get domain events before saving
        var domainEvents = ChangeTracker
            .Entries<User>()
            .Where(e => e.Entity.DomainEvents.Any())
            .SelectMany(e => e.Entity.DomainEvents)
            .ToList();

        // Save changes first
        var result = await base.SaveChangesAsync(cancellationToken);

        // Publish domain events after successful save
        foreach (var domainEvent in domainEvents)
        {
            await _mediator.Publish(domainEvent, cancellationToken);
        }

        // Clear domain events
        ChangeTracker
            .Entries<User>()
            .Where(e => e.Entity.DomainEvents.Any())
            .ToList()
            .ForEach(e => e.Entity.ClearDomainEvents());

        return result;
    }
}
```

### Resilience Patterns with Polly

```csharp
// Retry policy configuration
public static class ResiliencePolicies
{
    public static IAsyncPolicy<HttpResponseMessage> GetRetryPolicy()
    {
        return Policy
            .HandleResult<HttpResponseMessage>(r => !r.IsSuccessStatusCode)
            .Or<HttpRequestException>()
            .Or<TaskCanceledException>()
            .WaitAndRetryAsync(
                retryCount: 3,
                sleepDurationProvider: retryAttempt => TimeSpan.FromSeconds(Math.Pow(2, retryAttempt)),
                onRetry: (outcome, duration, retryCount, context) =>
                {
                    var logger = context.GetLogger();
                    logger?.LogWarning("Retry {RetryCount} after {Duration}s due to: {Reason}", 
                        retryCount, duration.TotalSeconds, outcome.Exception?.Message ?? outcome.Result?.StatusCode.ToString());
                });
    }

    public static IAsyncPolicy GetCircuitBreakerPolicy()
    {
        return Policy
            .Handle<HttpRequestException>()
            .Or<TaskCanceledException>()
            .CircuitBreakerAsync(
                handledEventsAllowedBeforeBreaking: 3,
                durationOfBreak: TimeSpan.FromSeconds(30),
                onBreak: (exception, duration) =>
                {
                    // Log circuit breaker opened
                },
                onReset: () =>
                {
                    // Log circuit breaker closed
                });
    }
}

// Resilient HTTP client
public class ResilientHttpService
{
    private readonly HttpClient _httpClient;
    private readonly IAsyncPolicy<HttpResponseMessage> _retryPolicy;
    private readonly IAsyncPolicy _circuitBreakerPolicy;
    private readonly ILogger<ResilientHttpService> _logger;

    public ResilientHttpService(
        HttpClient httpClient,
        ILogger<ResilientHttpService> logger)
    {
        _httpClient = httpClient;
        _logger = logger;
        _retryPolicy = ResiliencePolicies.GetRetryPolicy();
        _circuitBreakerPolicy = ResiliencePolicies.GetCircuitBreakerPolicy();
    }

    public async Task<T?> GetAsync<T>(string endpoint, CancellationToken cancellationToken = default)
    {
        try
        {
            var response = await _circuitBreakerPolicy.ExecuteAsync(async () =>
            {
                return await _retryPolicy.ExecuteAsync(async () =>
                {
                    _logger.LogDebug("Making HTTP GET request to {Endpoint}", endpoint);
                    return await _httpClient.GetAsync(endpoint, cancellationToken);
                });
            });

            if (response.IsSuccessStatusCode)
            {
                var content = await response.Content.ReadAsStringAsync(cancellationToken);
                return JsonSerializer.Deserialize<T>(content, new JsonSerializerOptions
                {
                    PropertyNameCaseInsensitive = true
                });
            }

            _logger.LogWarning("HTTP GET to {Endpoint} returned {StatusCode}", endpoint, response.StatusCode);
            return default;
        }
        catch (Exception ex)
        {
            _logger.LogError(ex, "Failed to make HTTP GET request to {Endpoint}", endpoint);
            return default;
        }
    }
}
```

## 🔐 Advanced Security Patterns

### JWT Token Management

```csharp
public class JwtTokenService
{
    private readonly JwtOptions _jwtOptions;
    private readonly ILogger<JwtTokenService> _logger;

    public JwtTokenService(IOptions<JwtOptions> jwtOptions, ILogger<JwtTokenService> logger)
    {
        _jwtOptions = jwtOptions.Value;
        _logger = logger;
    }

    public string GenerateAccessToken(User user, IEnumerable<string> roles)
    {
        var claims = new List<Claim>
        {
            new(ClaimTypes.NameIdentifier, user.UserId.ToString()),
            new(ClaimTypes.Email, user.Email),
            new(ClaimTypes.Name, $"{user.FirstName} {user.LastName}"),
            new("jti", Guid.NewGuid().ToString()),
            new("iat", DateTimeOffset.UtcNow.ToUnixTimeSeconds().ToString(), ClaimValueTypes.Integer64)
        };

        claims.AddRange(roles.Select(role => new Claim(ClaimTypes.Role, role)));

        var key = new SymmetricSecurityKey(Encoding.UTF8.GetBytes(_jwtOptions.SecretKey));
        var credentials = new SigningCredentials(key, SecurityAlgorithms.HmacSha256);

        var token = new JwtSecurityToken(
            issuer: _jwtOptions.Issuer,
            audience: _jwtOptions.Audience,
            claims: claims,
            expires: DateTime.UtcNow.AddMinutes(_jwtOptions.ExpirationMinutes),
            signingCredentials: credentials);

        return new JwtSecurityTokenHandler().WriteToken(token);
    }

    public string GenerateRefreshToken()
    {
        var randomBytes = new byte[32];
        using var rng = RandomNumberGenerator.Create();
        rng.GetBytes(randomBytes);
        return Convert.ToBase64String(randomBytes);
    }

    public ClaimsPrincipal? ValidateToken(string token)
    {
        try
        {
            var tokenHandler = new JwtSecurityTokenHandler();
            var key = Encoding.UTF8.GetBytes(_jwtOptions.SecretKey);

            var validationParameters = new TokenValidationParameters
            {
                ValidateIssuerSigningKey = true,
                IssuerSigningKey = new SymmetricSecurityKey(key),
                ValidateIssuer = true,
                ValidIssuer = _jwtOptions.Issuer,
                ValidateAudience = true,
                ValidAudience = _jwtOptions.Audience,
                ValidateLifetime = true,
                ClockSkew = TimeSpan.Zero
            };

            var principal = tokenHandler.ValidateToken(token, validationParameters, out _);
            return principal;
        }
        catch (Exception ex)
        {
            _logger.LogWarning(ex, "Token validation failed");
            return null;
        }
    }
}
```

### Authorization Policies

```csharp
// Custom authorization requirements
public class MinimumAgeRequirement : IAuthorizationRequirement
{
    public int MinimumAge { get; }

    public MinimumAgeRequirement(int minimumAge)
    {
        MinimumAge = minimumAge;
    }
}

public class MinimumAgeHandler : AuthorizationHandler<MinimumAgeRequirement>
{
    protected override Task HandleRequirementAsync(
        AuthorizationHandlerContext context,
        MinimumAgeRequirement requirement)
    {
        var dateOfBirthClaim = context.User.FindFirst(c => c.Type == "date_of_birth");
        
        if (dateOfBirthClaim != null && DateTime.TryParse(dateOfBirthClaim.Value, out var dateOfBirth))
        {
            var age = DateTime.Today.Year - dateOfBirth.Year;
            if (dateOfBirth.Date > DateTime.Today.AddYears(-age))
                age--;

            if (age >= requirement.MinimumAge)
            {
                context.Succeed(requirement);
            }
        }

        return Task.CompletedTask;
    }
}

// Registration in Program.cs
builder.Services.AddAuthorization(options =>
{
    options.AddPolicy("Over18", policy =>
        policy.Requirements.Add(new MinimumAgeRequirement(18)));
    
    options.AddPolicy("AdminOnly", policy =>
        policy.RequireRole("Administrator"));
    
    options.AddPolicy("ManagerOrAdmin", policy =>
        policy.RequireRole("Manager", "Administrator"));
});

builder.Services.AddScoped<IAuthorizationHandler, MinimumAgeHandler>();

// Usage in controllers
[HttpGet("sensitive-data")]
[Authorize(Policy = "Over18")]
public async Task<ActionResult> GetSensitiveData()
{
    // Implementation
    return Ok();
}
```

## 📚 Useful Resources

### Essential .NET Tools and Libraries

- **.NET CLI Documentation**: https://docs.microsoft.com/en-us/dotnet/core/tools/
- **Entity Framework Core**: https://docs.microsoft.com/en-us/ef/core/
- **ASP.NET Core**: https://docs.microsoft.com/en-us/aspnet/core/
- **xUnit**: https://xunit.net/
- **FluentAssertions**: https://fluentassertions.com/
- **NSubstitute**: https://nsubstitute.github.io/
- **Serilog**: https://serilog.net/
- **AutoMapper**: https://automapper.org/
- **FluentValidation**: https://docs.fluentvalidation.net/
- **MediatR**: https://github.com/jbogard/MediatR
- **Polly**: https://github.com/App-vNext/Polly
- **Bogus**: https://github.com/bchavez/Bogus

### .NET Best Practices Resources

- **Microsoft .NET Guidelines**: https://docs.microsoft.com/en-us/dotnet/standard/design-guidelines/
- **.NET Application Architecture Guides**: https://docs.microsoft.com/en-us/dotnet/architecture/
- **C# Coding Conventions**: https://docs.microsoft.com/en-us/dotnet/csharp/fundamentals/coding-style/
- **Clean Architecture**: https://blog.cleancoder.com/uncle-bob/2012/08/13/the-clean-architecture.html
- **Domain-Driven Design**: https://docs.microsoft.com/en-us/dotnet/architecture/microservices/microservice-ddd-cqrs-patterns/

## ⚠️ Important Notes

- **NEVER ASSUME OR GUESS** - When in doubt, ask for clarification about requirements, especially regarding business logic and data models
- **Always verify project structure** and namespace organization before implementation
- **Keep CLAUDE.md updated** when adding new patterns, dependencies, or architectural decisions
- **Test your code thoroughly** - No feature is complete without comprehensive unit and integration tests
- **Document your decisions** - Use XML comments for APIs and maintain architectural decision records (ADRs)
- **Follow security best practices** - Never commit secrets, always validate inputs, use HTTPS
- **Use the Result pattern** for error handling instead of throwing exceptions for business logic
- **Prefer composition over inheritance** for better flexibility and testability
- **Always use CancellationTokens** in async methods to support cancellation
- **Follow Entity Framework best practices** - use projections, avoid N+1 queries, configure relationships properly

## 🔍 Search and Navigation Commands

**CRITICAL**: Use modern .NET CLI tools and cross-platform commands:

```bash
# Search for code patterns (Windows/Linux/Mac)
# Using PowerShell
Get-ChildItem -Recurse -Filter "*.cs" | Select-String "IUserService" -CaseSensitive

# Using bash/zsh
find . -name "*.cs" -type f -exec grep -l "IUserService" {} \;

# Using ripgrep (recommended - install via package manager)
rg "IUserService" --type cs

# Find TODO/FIXME comments
rg "TODO|FIXME|HACK|NOTE" --type cs

# List project references
dotnet list reference

# List package references with versions
dotnet list package

# Find outdated packages
dotnet list package --outdated

# Search for specific patterns in csproj files
rg "<PackageReference" --type xml

# Find all controllers
rg "class.*Controller" --type cs

# Find all entities/models
rg "class.*\s*:\s*.*Entity|class.*Model" --type cs
```

## 📖 GitHub Flow Workflow Summary

```
main (protected) ←── Pull Request ←── feature/your-feature
      ↓                                      ↑
   production                            development
```

### Daily Workflow:

1. `git checkout main && git pull origin main`
2. `git checkout -b feature/new-feature`
3. Make changes + write tests + run tests locally
4. `git add . && git commit -m "feat: add new feature"`
5. `git push origin feature/new-feature`
6. Create Pull Request → Code Review → Merge to main
7. Automatic deployment to production

### Branch Protection Rules:
- Require pull request reviews
- Require status checks to pass (CI/CD pipeline)
- Require branches to be up to date before merging
- No direct pushes to main

---

_This document is a living guide. Update it as the project evolves and new .NET patterns emerge. Always prioritize code quality, security, and maintainability over speed of delivery._m