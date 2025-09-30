# Implementation Guide

**For:** Development Team  
**Version:** 1.0  
**Date:** September 30, 2025  

---

## Quick Start for Developers

### Prerequisites

1. **.NET 8.0 SDK** installed
2. **Visual Studio 2022** or **VS Code** with C# extension
3. **Git** for version control
4. **Docker** (optional, for containerized deployment)

### Initial Setup

```bash
# Clone repository
cd /Users/vshanmu/3OSG

# Create new solution
dotnet new sln -n MBCNTR.Pipeline

# Create projects
dotnet new classlib -n MBCNTR.Pipeline.Core -o MBCNTR.Pipeline/MBCNTR.Pipeline.Core
dotnet new classlib -n MBCNTR.Pipeline.Configuration -o MBCNTR.Pipeline/MBCNTR.Pipeline.Configuration
dotnet new classlib -n MBCNTR.Pipeline.Stages -o MBCNTR.Pipeline/MBCNTR.Pipeline.Stages
dotnet new classlib -n MBCNTR.Pipeline.DataProcessing -o MBCNTR.Pipeline/MBCNTR.Pipeline.DataProcessing
dotnet new classlib -n MBCNTR.Pipeline.Infrastructure -o MBCNTR.Pipeline/MBCNTR.Pipeline.Infrastructure
dotnet new console -n MBCNTR.Pipeline.Host -o MBCNTR.Pipeline/MBCNTR.Pipeline.Host
dotnet new xunit -n MBCNTR.Pipeline.Tests.Unit -o MBCNTR.Pipeline/MBCNTR.Pipeline.Tests/Unit.Tests
dotnet new xunit -n MBCNTR.Pipeline.Tests.Integration -o MBCNTR.Pipeline/MBCNTR.Pipeline.Tests/Integration.Tests

# Add projects to solution
dotnet sln MBCNTR.Pipeline.sln add MBCNTR.Pipeline/MBCNTR.Pipeline.Core/MBCNTR.Pipeline.Core.csproj
dotnet sln MBCNTR.Pipeline.sln add MBCNTR.Pipeline/MBCNTR.Pipeline.Configuration/MBCNTR.Pipeline.Configuration.csproj
dotnet sln MBCNTR.Pipeline.sln add MBCNTR.Pipeline/MBCNTR.Pipeline.Stages/MBCNTR.Pipeline.Stages.csproj
dotnet sln MBCNTR.Pipeline.sln add MBCNTR.Pipeline/MBCNTR.Pipeline.DataProcessing/MBCNTR.Pipeline.DataProcessing.csproj
dotnet sln MBCNTR.Pipeline.sln add MBCNTR.Pipeline/MBCNTR.Pipeline.Infrastructure/MBCNTR.Pipeline.Infrastructure.csproj
dotnet sln MBCNTR.Pipeline.sln add MBCNTR.Pipeline/MBCNTR.Pipeline.Host/MBCNTR.Pipeline.Host.csproj
dotnet sln MBCNTR.Pipeline.sln add MBCNTR.Pipeline/MBCNTR.Pipeline.Tests/Unit.Tests/MBCNTR.Pipeline.Tests.Unit.csproj
dotnet sln MBCNTR.Pipeline.sln add MBCNTR.Pipeline/MBCNTR.Pipeline.Tests/Integration.Tests/MBCNTR.Pipeline.Tests.Integration.csproj

# Add project references
cd MBCNTR.Pipeline/MBCNTR.Pipeline.Host
dotnet add reference ../MBCNTR.Pipeline.Core/MBCNTR.Pipeline.Core.csproj
dotnet add reference ../MBCNTR.Pipeline.Configuration/MBCNTR.Pipeline.Configuration.csproj
dotnet add reference ../MBCNTR.Pipeline.Stages/MBCNTR.Pipeline.Stages.csproj
dotnet add reference ../MBCNTR.Pipeline.Infrastructure/MBCNTR.Pipeline.Infrastructure.csproj

cd ../MBCNTR.Pipeline.Stages
dotnet add reference ../MBCNTR.Pipeline.Core/MBCNTR.Pipeline.Core.csproj
dotnet add reference ../MBCNTR.Pipeline.Configuration/MBCNTR.Pipeline.Configuration.csproj
dotnet add reference ../MBCNTR.Pipeline.DataProcessing/MBCNTR.Pipeline.DataProcessing.csproj

cd ../MBCNTR.Pipeline.DataProcessing
dotnet add reference ../MBCNTR.Pipeline.Core/MBCNTR.Pipeline.Core.csproj
dotnet add reference ../MBCNTR.Pipeline.Configuration/MBCNTR.Pipeline.Configuration.csproj

# Add NuGet packages
cd ../MBCNTR.Pipeline.Host
dotnet add package Microsoft.Extensions.DependencyInjection
dotnet add package Microsoft.Extensions.Logging
dotnet add package Serilog.Extensions.Logging
dotnet add package Serilog.Sinks.Console
dotnet add package Serilog.Sinks.File
dotnet add package System.CommandLine

cd ../MBCNTR.Pipeline.Configuration
dotnet add package Microsoft.Extensions.Configuration
dotnet add package Microsoft.Extensions.Configuration.Json

cd ../MBCNTR.Pipeline.Tests/Unit.Tests
dotnet add package FluentAssertions
dotnet add package Moq
```

---

## Development Workflow

### Step-by-Step Implementation

#### **Phase 1: Core Interfaces (Day 1-2)**

**Task 1.1: Create IPipelineStage**

File: `MBCNTR.Pipeline.Core/Interfaces/IPipelineStage.cs`

```csharp
namespace MBCNTR.Pipeline.Core.Interfaces;

public interface IPipelineStage
{
    string StageName { get; }
    int Order { get; }
    IReadOnlyList<string> Dependencies { get; }
    
    Task<ValidationResult> ValidateAsync(PipelineContext context);
    Task<StageResult> ExecuteAsync(PipelineContext context);
    Task CleanupAsync(PipelineContext context);
}
```

✅ **Test It**:
```csharp
// Unit.Tests/Core/IPipelineStageTests.cs
[Fact]
public void IPipelineStage_Should_Have_Required_Properties()
{
    // Create a mock implementation
    var mock = new Mock<IPipelineStage>();
    mock.Setup(s => s.StageName).Returns("TestStage");
    mock.Setup(s => s.Order).Returns(1);
    
    var stage = mock.Object;
    
    Assert.Equal("TestStage", stage.StageName);
    Assert.Equal(1, stage.Order);
}
```

**Task 1.2: Create Models**

Create these in `MBCNTR.Pipeline.Core/Models/`:
- `PipelineContext.cs`
- `PipelineResult.cs`
- `StageResult.cs`
- `ValidationResult.cs`
- `StageMetrics.cs`

✅ **Test Each Model**:
```csharp
[Fact]
public void StageResult_Success_Should_Set_IsSuccess_True()
{
    var result = StageResult.Success(100, 5000);
    
    Assert.True(result.IsSuccess);
    Assert.Equal(100, result.RecordsProcessed);
    Assert.Equal(5000, result.BytesProcessed);
}
```

**Task 1.3: Create PipelineOrchestrator Skeleton**

File: `MBCNTR.Pipeline.Core/PipelineOrchestrator.cs`

Start with a minimal implementation:

```csharp
public class PipelineOrchestrator
{
    private readonly IEnumerable<IPipelineStage> _stages;
    private readonly ILogger<PipelineOrchestrator> _logger;
    
    public PipelineOrchestrator(
        IEnumerable<IPipelineStage> stages,
        ILogger<PipelineOrchestrator> logger)
    {
        _stages = stages;
        _logger = logger;
    }
    
    public async Task<PipelineResult> RunAsync(
        string jobId, 
        string clientId,
        CancellationToken cancellationToken = default)
    {
        _logger.LogInformation("Pipeline started for Job={JobId}", jobId);
        
        // TODO: Implement orchestration logic
        await Task.Delay(100); // Placeholder
        
        return PipelineResult.Success(
            new Dictionary<string, string>(),
            new Dictionary<string, StageMetrics>(),
            TimeSpan.FromMilliseconds(100));
    }
}
```

✅ **Test It**:
```csharp
[Fact]
public async Task PipelineOrchestrator_Should_Execute_Successfully()
{
    var stages = Enumerable.Empty<IPipelineStage>();
    var logger = Mock.Of<ILogger<PipelineOrchestrator>>();
    
    var orchestrator = new PipelineOrchestrator(stages, logger);
    var result = await orchestrator.RunAsync("69172", "503");
    
    Assert.True(result.IsSuccess);
}
```

---

#### **Phase 2: Configuration System (Day 3-4)**

**Task 2.1: Create Configuration Models**

File: `MBCNTR.Pipeline.Configuration/Models/ClientConfiguration.cs`

```csharp
public class ClientConfiguration
{
    public string ShortClientId { get; set; } = string.Empty;
    public string FullClientId { get; set; } = string.Empty;
    public string DisplayName { get; set; } = string.Empty;
    public int InputRecordLength { get; set; }
    public int OutputRecordLength { get; set; }
    public Dictionary<string, string> DDFiles { get; set; } = new();
    public Dictionary<string, StageConfiguration> Stages { get; set; } = new();
    public ValidationConfiguration Validation { get; set; } = new();
}
```

**Task 2.2: Create Configuration Loader**

File: `MBCNTR.Pipeline.Configuration/Loaders/ClientConfigurationLoader.cs`

```csharp
public class ClientConfigurationLoader
{
    private readonly string _configBasePath;
    
    public ClientConfigurationLoader(string configBasePath = "./config")
    {
        _configBasePath = configBasePath;
    }
    
    public async Task<ClientConfiguration> LoadAsync(string clientId)
    {
        var configPath = Path.Combine(
            _configBasePath, 
            "clients", 
            clientId, 
            "client.json");
        
        if (!File.Exists(configPath))
        {
            throw new FileNotFoundException($"Client config not found: {configPath}");
        }
        
        var json = await File.ReadAllTextAsync(configPath);
        var config = JsonSerializer.Deserialize<ClientConfiguration>(json);
        
        if (config == null)
        {
            throw new InvalidOperationException($"Failed to parse config: {configPath}");
        }
        
        return config;
    }
}
```

✅ **Test It**:
```csharp
[Fact]
public async Task ClientConfigurationLoader_Should_Load_Valid_Config()
{
    // Arrange: Create test config file
    var testConfigPath = Path.Combine(TestContext.TestDataPath, "config");
    Directory.CreateDirectory(Path.Combine(testConfigPath, "clients", "503"));
    
    var config = new ClientConfiguration
    {
        ShortClientId = "503",
        FullClientId = "2503",
        InputRecordLength = 4000
    };
    
    var json = JsonSerializer.Serialize(config);
    await File.WriteAllTextAsync(
        Path.Combine(testConfigPath, "clients", "503", "client.json"),
        json);
    
    // Act
    var loader = new ClientConfigurationLoader(testConfigPath);
    var loaded = await loader.LoadAsync("503");
    
    // Assert
    Assert.Equal("503", loaded.ShortClientId);
    Assert.Equal("2503", loaded.FullClientId);
    Assert.Equal(4000, loaded.InputRecordLength);
}
```

**Task 2.3: Create DD File Parser**

File: `MBCNTR.Pipeline.Configuration/Loaders/DDFileParser.cs`

```csharp
public class DDFileParser
{
    public CompiledSchema Parse(string ddFilePath)
    {
        if (!File.Exists(ddFilePath))
        {
            throw new FileNotFoundException($"DD file not found: {ddFilePath}");
        }
        
        var fields = new List<FieldDefinition>();
        var lines = File.ReadAllLines(ddFilePath);
        
        // Skip header
        foreach (var line in lines.Skip(1))
        {
            if (string.IsNullOrWhiteSpace(line))
                continue;
            
            var parts = line.Split(',');
            if (parts.Length < 5)
                continue;
            
            fields.Add(new FieldDefinition
            {
                Name = parts[0].Trim(),
                Offset = int.Parse(parts[1].Trim()),
                Length = int.Parse(parts[2].Trim()),
                Type = ParseFieldType(parts[3].Trim()),
                DecimalPlaces = int.Parse(parts[4].Trim())
            });
        }
        
        return new CompiledSchema
        {
            Fields = fields,
            TotalLength = fields.Max(f => f.Offset + f.Length)
        };
    }
    
    private FieldType ParseFieldType(string type)
    {
        return type switch
        {
            "Text" => FieldType.Text,
            "Number" => FieldType.Number,
            "Packed Number" => FieldType.PackedNumber,
            "Mixed" => FieldType.Mixed,
            _ => throw new ArgumentException($"Unknown field type: {type}")
        };
    }
}
```

---

#### **Phase 3: Data Processing (Day 5-7)**

**Task 3.1: Implement EBCDIC Decoder**

File: `MBCNTR.Pipeline.DataProcessing/Decoders/EbcdicDecoder.cs`

```csharp
public class EbcdicDecoder : IFieldDecoder
{
    private static readonly Encoding Ebcdic = Encoding.GetEncoding(37); // IBM037
    private static readonly Encoding Ascii = Encoding.ASCII;
    
    public void DecodeField(
        byte[] input, 
        int inputOffset, 
        int length,
        byte[] output,
        int outputOffset)
    {
        // Convert EBCDIC to ASCII
        var ebcdicChars = Ebcdic.GetString(input, inputOffset, length);
        var asciiBytes = Ascii.GetBytes(ebcdicChars);
        
        Array.Copy(asciiBytes, 0, output, outputOffset, Math.Min(length, asciiBytes.Length));
    }
}
```

✅ **Test It**:
```csharp
[Theory]
[InlineData(new byte[] { 0xC8, 0x85, 0x93, 0x93, 0x96 }, "Hello")]
[InlineData(new byte[] { 0xE6, 0x96, 0x99, 0x93, 0x84 }, "World")]
public void EbcdicDecoder_Should_Convert_Correctly(byte[] input, string expected)
{
    var decoder = new EbcdicDecoder();
    var output = new byte[input.Length];
    
    decoder.DecodeField(input, 0, input.Length, output, 0);
    
    var result = Encoding.ASCII.GetString(output);
    Assert.Equal(expected, result);
}
```

**Task 3.2: Implement Packed Decimal Decoder**

File: `MBCNTR.Pipeline.DataProcessing/Decoders/PackedDecimalDecoder.cs`

```csharp
public class PackedDecimalDecoder : IFieldDecoder
{
    public decimal Decode(byte[] data, int offset, int length, int decimalPlaces)
    {
        long value = 0;
        bool isNegative = false;
        
        for (int i = 0; i < length; i++)
        {
            byte b = data[offset + i];
            
            if (i == length - 1)
            {
                // Last byte: high nibble is digit, low nibble is sign
                int digit = (b >> 4) & 0x0F;
                value = value * 10 + digit;
                
                int sign = b & 0x0F;
                isNegative = (sign == 0x0D); // 0xD = negative
            }
            else
            {
                // Both nibbles are digits
                int highDigit = (b >> 4) & 0x0F;
                int lowDigit = b & 0x0F;
                value = value * 10 + highDigit;
                value = value * 10 + lowDigit;
            }
        }
        
        decimal result = value;
        
        // Apply decimal places
        if (decimalPlaces > 0)
        {
            result /= (decimal)Math.Pow(10, decimalPlaces);
        }
        
        return isNegative ? -result : result;
    }
}
```

✅ **Test It**:
```csharp
[Theory]
[InlineData(new byte[] { 0x12, 0x34, 0x5C }, 2, 123.45)]  // +123.45
[InlineData(new byte[] { 0x12, 0x34, 0x5D }, 2, -123.45)] // -123.45
[InlineData(new byte[] { 0x00, 0x00, 0x0C }, 2, 0.00)]    // +0.00
public void PackedDecimalDecoder_Should_Decode_Correctly(
    byte[] input, int decimals, decimal expected)
{
    var decoder = new PackedDecimalDecoder();
    var result = decoder.Decode(input, 0, input.Length, decimals);
    
    Assert.Equal(expected, result);
}
```

---

#### **Phase 4: Stages (Day 8-12)**

**Task 4.1: Create StageBase**

File: `MBCNTR.Pipeline.Stages/Common/StageBase.cs`

(See Technical Design Document for full implementation)

**Task 4.2: Implement Container Stage**

File: `MBCNTR.Pipeline.Stages/ContainerStage.cs`

Start with minimal implementation:

```csharp
public class ContainerStage : StageBase
{
    public override string StageName => "Container";
    public override int Order => 1;
    
    public ContainerStage(ILogger<ContainerStage> logger) 
        : base(logger)
    {
    }
    
    protected override async Task<StageResult> ExecuteCoreAsync(PipelineContext context)
    {
        Logger.LogInformation("Extracting container records from {InputFile}", context.InputFile);
        
        // TODO: Implement container extraction logic
        // For now, just copy input to output
        var outputFile = Path.Combine(context.OutputDirectory, $"{context.ShortJobId}.dat");
        File.Copy(context.InputFile, outputFile, overwrite: true);
        
        TrackIntermediateFile(context, "dat", outputFile);
        
        return StageResult.Success(0, 0);
    }
}
```

✅ **Test It**:
```csharp
[Fact]
public async Task ContainerStage_Should_Execute_Successfully()
{
    // Arrange
    var logger = Mock.Of<ILogger<ContainerStage>>();
    var stage = new ContainerStage(logger);
    
    var context = CreateTestContext("69172", "503");
    
    // Act
    var result = await stage.ExecuteAsync(context);
    
    // Assert
    Assert.True(result.IsSuccess);
    Assert.True(context.IntermediateFiles.ContainsKey("dat"));
}
```

**Task 4.3: Implement Remaining Stages**

Follow the same pattern for:
- `EbcdicConversionStage`
- `KeyEnrichmentStage`
- `MB2000ConversionStage`
- `ValidationStage`

---

#### **Phase 5: Integration (Day 13-15)**

**Task 5.1: Wire Up Dependency Injection**

File: `MBCNTR.Pipeline.Host/Program.cs`

```csharp
using Microsoft.Extensions.DependencyInjection;
using Microsoft.Extensions.Logging;
using Serilog;
using MBCNTR.Pipeline.Core;
using MBCNTR.Pipeline.Core.Interfaces;
using MBCNTR.Pipeline.Stages;

// Setup Serilog
Log.Logger = new LoggerConfiguration()
    .WriteTo.Console()
    .WriteTo.File("logs/pipeline-.log", rollingInterval: RollingInterval.Day)
    .CreateLogger();

// Build service provider
var services = new ServiceCollection();

// Logging
services.AddLogging(builder =>
{
    builder.AddSerilog(dispose: true);
});

// Register stages
services.AddTransient<IPipelineStage, ContainerStage>();
services.AddTransient<IPipelineStage, EbcdicConversionStage>();
services.AddTransient<IPipelineStage, KeyEnrichmentStage>();
services.AddTransient<IPipelineStage, MB2000ConversionStage>();
services.AddTransient<IPipelineStage, ValidationStage>();

// Register orchestrator
services.AddSingleton<PipelineOrchestrator>();

// Register other services
services.AddSingleton<ISchemaLoader, SchemaLoader>();
services.AddSingleton<IValidationService, ValidationService>();
services.AddTransient<IFieldDecoder, EbcdicDecoder>();

var serviceProvider = services.BuildServiceProvider();

// Run pipeline
var orchestrator = serviceProvider.GetRequiredService<PipelineOrchestrator>();
var result = await orchestrator.RunAsync("69172", "503");

if (result.IsSuccess)
{
    Console.WriteLine("✅ Pipeline completed successfully");
    return 0;
}
else
{
    Console.WriteLine($"❌ Pipeline failed: {result.ErrorMessage}");
    return 1;
}
```

**Task 5.2: End-to-End Test**

File: `Integration.Tests/PipelineIntegrationTests.cs`

```csharp
public class PipelineIntegrationTests : IDisposable
{
    private readonly ServiceProvider _serviceProvider;
    private readonly string _testDataPath;
    
    public PipelineIntegrationTests()
    {
        _testDataPath = Path.Combine(TestContext.TestDirectory, "TestData");
        
        var services = new ServiceCollection();
        // ... setup services as in Program.cs
        _serviceProvider = services.BuildServiceProvider();
    }
    
    [Fact]
    public async Task Pipeline_Should_Process_Job69172_Successfully()
    {
        // Arrange
        SetupTestData("69172");
        var orchestrator = _serviceProvider.GetRequiredService<PipelineOrchestrator>();
        
        // Act
        var result = await orchestrator.RunAsync("69172", "503");
        
        // Assert
        result.IsSuccess.Should().BeTrue();
        result.OutputFiles.Should().ContainKey("p.set");
        
        // Verify output file exists
        var outputFile = result.OutputFiles["p.set"];
        File.Exists(outputFile).Should().BeTrue();
    }
    
    public void Dispose()
    {
        _serviceProvider?.Dispose();
    }
}
```

---

## Coding Standards

### Naming Conventions

- **Namespaces**: `MBCNTR.Pipeline.<Area>`
- **Classes**: PascalCase (e.g., `PipelineOrchestrator`)
- **Interfaces**: IPascalCase (e.g., `IPipelineStage`)
- **Methods**: PascalCase (e.g., `ExecuteAsync`)
- **Private fields**: `_camelCase` (e.g., `_logger`)
- **Parameters**: camelCase (e.g., `jobId`)

### Async/Await

- All I/O operations must be async
- Use `async Task` for void methods
- Use `async Task<T>` for methods returning values
- Suffix async methods with `Async`

```csharp
// Good
public async Task<StageResult> ExecuteAsync(PipelineContext context)
{
    await File.WriteAllTextAsync(path, content);
    return StageResult.Success();
}

// Bad
public StageResult Execute(PipelineContext context)
{
    File.WriteAllText(path, content); // Synchronous I/O
    return StageResult.Success();
}
```

### Error Handling

- Use specific exception types
- Log exceptions with context
- Don't swallow exceptions

```csharp
// Good
try
{
    await ProcessRecordAsync(record);
}
catch (InvalidDataException ex)
{
    _logger.LogError(
        ex, 
        "Invalid data at record {RecordNum}", 
        recordNumber);
    throw new DataProcessingException(
        $"Record {recordNumber} validation failed", 
        recordNumber);
}

// Bad
try
{
    await ProcessRecordAsync(record);
}
catch
{
    // Swallowed exception - NO!
}
```

### Logging Best Practices

```csharp
// Use structured logging
_logger.LogInformation(
    "[{JobId}] Processing record {RecordNum}/{Total}",
    context.JobId, currentRecord, totalRecords);

// Don't use string interpolation
_logger.LogInformation($"Processing {currentRecord}"); // BAD

// Use log levels appropriately
_logger.LogDebug("Detailed diagnostic info");
_logger.LogInformation("Normal operation");
_logger.LogWarning("Unexpected but recoverable");
_logger.LogError(ex, "Operation failed");
```

### Unit Test Structure

```csharp
[Fact]
public void Method_Should_Behavior_When_Condition()
{
    // Arrange
    var input = CreateTestInput();
    var sut = new SystemUnderTest();
    
    // Act
    var result = sut.Method(input);
    
    // Assert
    result.Should().Be(expectedValue);
}
```

---

## Debugging Tips

### Enable Detailed Logging

```bash
# In appsettings.json, set MinimumLevel to Debug
dotnet run -- run --job 69172 --client 503

# Or via environment variable
export Serilog__MinimumLevel__Default=Debug
dotnet run -- run --job 69172 --client 503
```

### Attach Debugger to Specific Stage

```csharp
// In stage implementation
protected override async Task<StageResult> ExecuteCoreAsync(PipelineContext context)
{
    #if DEBUG
    if (Debugger.IsAttached)
    {
        Debugger.Break(); // Breakpoint here
    }
    #endif
    
    // ... rest of implementation
}
```

### Inspect Intermediate Files

All intermediate files are preserved in `OutputDirectory`:

```bash
ls -lah /data/output/69172/
# 69172.4300
# 69172.dat
# 69172.dat.asc
# 69172.dat.asc.11.1.p.keyed
# 69172p.set
```

### Compare with Legacy Output

```bash
# Byte-level comparison
cmp -l /expected/69172/69172p.set /data/output/69172/69172p.set

# Visual diff
xxd /expected/69172/69172p.set > expected.hex
xxd /data/output/69172/69172p.set > actual.hex
diff expected.hex actual.hex
```

---

## Performance Optimization

### Profile Your Code

```csharp
// Use Stopwatch for performance measurement
var sw = Stopwatch.StartNew();
await ProcessRecordsAsync();
sw.Stop();
_logger.LogInformation("Processed in {ElapsedMs}ms", sw.ElapsedMilliseconds);
```

### Use Spans for Byte Operations

```csharp
// Instead of array copies
Array.Copy(source, 0, dest, 0, length);

// Use spans
var sourceSpan = source.AsSpan(0, length);
var destSpan = dest.AsSpan(0, length);
sourceSpan.CopyTo(destSpan);
```

### Batch File I/O

```csharp
// Good: Use streams for large files
using var stream = File.OpenRead(path);
var buffer = new byte[8192];
while (await stream.ReadAsync(buffer, 0, buffer.Length) > 0)
{
    // Process buffer
}

// Bad: Read entire file into memory
var allBytes = File.ReadAllBytes(path); // Loads entire file
```

---

## Common Pitfalls

### 1. Forgetting to Track Intermediate Files

```csharp
// BAD: Output file not tracked
var outputFile = Path.Combine(context.OutputDirectory, "output.dat");
await File.WriteAllBytesAsync(outputFile, data);
// Stage completes, but next stage can't find the file!

// GOOD: Track the file
TrackIntermediateFile(context, "dat", outputFile);
```

### 2. Not Handling Cancellation

```csharp
// BAD: Ignores cancellation
public async Task<StageResult> ExecuteAsync(PipelineContext context)
{
    for (int i = 0; i < 1000000; i++)
    {
        await ProcessRecordAsync(i);
    }
}

// GOOD: Check cancellation token
public async Task<StageResult> ExecuteAsync(PipelineContext context)
{
    for (int i = 0; i < 1000000; i++)
    {
        context.CancellationToken.ThrowIfCancellationRequested();
        await ProcessRecordAsync(i);
    }
}
```

### 3. Hardcoding Paths

```csharp
// BAD: Hardcoded path
var ddFile = "/absolute/path/to/mb2000.dd";

// GOOD: Use configuration
var ddFile = context.ClientConfig.DDFiles["output"];
```

---

## Getting Help

### Documentation
- [Technical Design Document](./TECHNICAL-DESIGN-DOCUMENT.md)
- [Configuration Reference](./CONFIG-REFERENCE.md)
- [Migration Guide](./MIGRATION-GUIDE.md)

### Code Reviews
- All PRs require 1 approval
- Run tests before submitting: `dotnet test`
- Format code: `dotnet format`

### Contacts
- **Architecture Questions**: Architecture Team
- **Business Logic**: Business Analysts
- **Deployment**: DevOps Team

---

**Happy Coding! 🚀**
