# Technical Design Document: MBCNTR Pipeline Modernization

**Version:** 1.0  
**Date:** September 30, 2025  
**Status:** Ready for Implementation  
**Author:** Architecture Team  

---

## Table of Contents

1. [Executive Summary](#1-executive-summary)
2. [System Architecture](#2-system-architecture)
3. [Core Components](#3-core-components)
4. [Configuration System](#4-configuration-system)
5. [Pipeline Stages](#5-pipeline-stages)
6. [Data Models](#6-data-models)
7. [Error Handling & Logging](#7-error-handling--logging)
8. [Deployment Architecture](#8-deployment-architecture)
9. [Implementation Phases](#9-implementation-phases)
10. [Migration Strategy](#10-migration-strategy)
11. [Testing Strategy](#11-testing-strategy)
12. [Appendices](#12-appendices)

---

## 1. Executive Summary

### 1.1 Purpose
Replace legacy shell scripts with a modern, maintainable C# server application that processes mainframe billing data through a multi-stage pipeline.

### 1.2 Goals
- **100% Parity**: Byte-for-byte compatibility with legacy output
- **Configuration-Driven**: No code changes for new clients
- **Maintainable**: Clean architecture with testable components
- **Reliable**: Robust error handling and validation
- **Monitorable**: Comprehensive logging and metrics

### 1.3 Design Pattern
**Layered Pipeline Engine** with configuration-driven stages

### 1.4 Technology Stack
- **Runtime**: .NET 8.0 (LTS)
- **Language**: C# 12
- **Configuration**: JSON
- **Logging**: Serilog
- **DI Container**: Microsoft.Extensions.DependencyInjection
- **CLI Framework**: System.CommandLine
- **Testing**: xUnit + FluentAssertions

---

## 2. System Architecture

### 2.1 High-Level Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                     CLI Host Application                     │
│                    (MBCNTR.Pipeline.Host)                    │
└────────────────────────────┬────────────────────────────────┘
                             │
                             ▼
┌─────────────────────────────────────────────────────────────┐
│                   Pipeline Orchestrator                      │
│  • Initialization     • Stage Execution    • Validation     │
│  • Error Recovery     • Metrics Collection • Cleanup        │
└────────────────────────────┬────────────────────────────────┘
                             │
           ┌─────────────────┼─────────────────┐
           │                 │                 │
           ▼                 ▼                 ▼
    ┌───────────┐    ┌───────────┐    ┌───────────┐
    │  Stage 1  │    │  Stage 2  │    │  Stage 3  │
    │ Container │───▶│  EBCDIC   │───▶│  MB2000   │───▶ ...
    └─────┬─────┘    └─────┬─────┘    └─────┬─────┘
          │                │                │
          ▼                ▼                ▼
    ┌──────────────────────────────────────────────┐
    │          Configuration & Schema Layer         │
    │  • Client Config  • DD Files  • Overrides    │
    └──────────────────────────────────────────────┘
                         │
                         ▼
    ┌──────────────────────────────────────────────┐
    │         Infrastructure Services               │
    │  • Logging  • File I/O  • Validation         │
    └──────────────────────────────────────────────┘
```

### 2.2 Project Structure

```
MBCNTR.Pipeline/
│
├── MBCNTR.Pipeline.Core/              # Core interfaces & orchestration
│   ├── Interfaces/
│   │   ├── IPipelineStage.cs         # Stage contract
│   │   ├── ISchemaLoader.cs          # DD file loading
│   │   ├── IFieldMapper.cs           # Field mapping contract
│   │   ├── IFieldDecoder.cs          # Type decoding (EBCDIC, Packed, etc.)
│   │   ├── IFieldEncoder.cs          # Type encoding
│   │   └── IValidationService.cs     # Parity validation
│   ├── Models/
│   │   ├── PipelineContext.cs        # Execution context
│   │   ├── PipelineResult.cs         # Overall result
│   │   ├── StageResult.cs            # Stage-level result
│   │   ├── ValidationResult.cs       # Validation outcome
│   │   └── StageMetrics.cs           # Performance metrics
│   ├── PipelineOrchestrator.cs       # Main orchestration logic
│   └── MBCNTR.Pipeline.Core.csproj
│
├── MBCNTR.Pipeline.Configuration/     # Configuration management
│   ├── Models/
│   │   ├── ClientConfiguration.cs    # Per-client settings
│   │   ├── StageConfiguration.cs     # Per-stage settings
│   │   ├── ValidationConfiguration.cs
│   │   └── GlobalConfiguration.cs    # Pipeline-wide settings
│   ├── Schema/
│   │   ├── FieldDefinition.cs        # DD file field model
│   │   ├── CompiledSchema.cs         # Runtime schema
│   │   └── FieldType.cs              # Enum: Text, Number, Packed, Mixed
│   ├── Loaders/
│   │   ├── ClientConfigurationLoader.cs
│   │   ├── DDFileParser.cs           # CSV DD file parser
│   │   ├── OverrideLoader.cs         # JSON overrides
│   │   └── SchemaCompiler.cs         # DD → Runtime schema
│   └── MBCNTR.Pipeline.Configuration.csproj
│
├── MBCNTR.Pipeline.Stages/            # Stage implementations
│   ├── Common/
│   │   ├── StageBase.cs              # Base class with common logic
│   │   └── StageException.cs         # Stage-specific exceptions
│   ├── ContainerStage.cs             # Step 1: Extract from container
│   ├── EbcdicConversionStage.cs      # Step 2: EBCDIC → ASCII
│   ├── RecordSplitStage.cs           # Step 2b: Split records
│   ├── KeyEnrichmentStage.cs         # Step 3: Add transaction keys
│   ├── MB2000ConversionStage.cs      # Step 4: Transform to MB2000
│   ├── ValidationStage.cs            # Step 5: Parity check
│   └── MBCNTR.Pipeline.Stages.csproj
│
├── MBCNTR.Pipeline.DataProcessing/    # Low-level data operations
│   ├── Decoders/
│   │   ├── EbcdicDecoder.cs          # EBCDIC → ASCII
│   │   ├── PackedDecimalDecoder.cs   # COMP-3 → decimal
│   │   ├── BinaryDecoder.cs          # COMP → integer
│   │   └── NumericDecoder.cs         # Display numeric
│   ├── Encoders/
│   │   ├── AsciiEncoder.cs
│   │   ├── PackedDecimalEncoder.cs
│   │   ├── BinaryEncoder.cs
│   │   └── NumericEncoder.cs
│   ├── FieldMapper.cs                # Generic field mapping engine
│   ├── BufferProcessor.cs            # Efficient byte buffer operations
│   └── MBCNTR.Pipeline.DataProcessing.csproj
│
├── MBCNTR.Pipeline.Infrastructure/    # Cross-cutting concerns
│   ├── Logging/
│   │   ├── SerilogConfiguration.cs   # Structured logging setup
│   │   └── LoggingExtensions.cs      # Helper methods
│   ├── FileSystem/
│   │   ├── FileSystemService.cs      # Abstraction for file I/O
│   │   └── PathResolver.cs           # Path normalization
│   ├── Validation/
│   │   ├── ParityValidator.cs        # Byte-level comparison
│   │   └── SchemaValidator.cs        # Config validation
│   ├── Monitoring/
│   │   ├── MetricsCollector.cs       # Performance metrics
│   │   └── HealthCheck.cs            # System health
│   └── MBCNTR.Pipeline.Infrastructure.csproj
│
├── MBCNTR.Pipeline.Host/              # CLI entry point
│   ├── Commands/
│   │   ├── RunCommand.cs             # Single job execution
│   │   ├── BatchCommand.cs           # Batch processing
│   │   ├── ValidateCommand.cs        # Config validation
│   │   └── WatchCommand.cs           # Watch folder mode
│   ├── Program.cs                    # Main entry point
│   ├── appsettings.json              # Default configuration
│   ├── appsettings.Production.json   # Production overrides
│   ├── Dockerfile                    # Container image
│   └── MBCNTR.Pipeline.Host.csproj
│
├── MBCNTR.Pipeline.Tests/             # Test projects
│   ├── Unit.Tests/
│   │   ├── Stages/                   # Stage tests
│   │   ├── DataProcessing/           # Decoder/Encoder tests
│   │   └── Configuration/            # Config loader tests
│   ├── Integration.Tests/
│   │   ├── PipelineTests.cs          # End-to-end tests
│   │   └── ParityTests.cs            # Validation tests
│   └── TestData/
│       ├── 69172/                    # Test job data
│       └── expected/                 # Expected outputs
│
└── config/                            # Runtime configuration
    ├── global/
    │   ├── pipeline-stages.json      # Stage definitions
    │   └── logging.json              # Log configuration
    ├── clients/
    │   ├── 503/
    │   │   ├── client.json           # Client settings
    │   │   ├── schemas/
    │   │   │   ├── mb1500.dd         # Input DD
    │   │   │   ├── mb2000.dd         # Output DD
    │   │   │   └── container.dd      # Container DD
    │   │   └── overrides/
    │   │       └── mb2000.overrides.json
    │   ├── 277/
    │   └── 588/
    └── README.md                      # Config documentation
```

---

## 3. Core Components

### 3.1 IPipelineStage Interface

**Purpose**: Contract for all pipeline stages

**Location**: `MBCNTR.Pipeline.Core/Interfaces/IPipelineStage.cs`

```csharp
namespace MBCNTR.Pipeline.Core.Interfaces;

/// <summary>
/// Defines the contract for a pipeline stage.
/// Each stage performs a specific transformation on the data.
/// </summary>
public interface IPipelineStage
{
    /// <summary>
    /// Unique identifier for the stage (e.g., "Container", "EBCDIC")
    /// </summary>
    string StageName { get; }
    
    /// <summary>
    /// Execution order (1, 2, 3, ...)
    /// </summary>
    int Order { get; }
    
    /// <summary>
    /// Optional: Stage dependencies (must execute after these stages)
    /// </summary>
    IReadOnlyList<string> Dependencies { get; }
    
    /// <summary>
    /// Pre-flight validation: Check if stage can execute
    /// </summary>
    /// <param name="context">Pipeline execution context</param>
    /// <returns>Validation result with any errors</returns>
    Task<ValidationResult> ValidateAsync(PipelineContext context);
    
    /// <summary>
    /// Execute the stage transformation
    /// </summary>
    /// <param name="context">Pipeline execution context</param>
    /// <returns>Stage execution result</returns>
    Task<StageResult> ExecuteAsync(PipelineContext context);
    
    /// <summary>
    /// Optional: Cleanup after execution (or on failure)
    /// </summary>
    /// <param name="context">Pipeline execution context</param>
    Task CleanupAsync(PipelineContext context);
}
```

### 3.2 PipelineOrchestrator

**Purpose**: Coordinates stage execution, error handling, and validation

**Location**: `MBCNTR.Pipeline.Core/PipelineOrchestrator.cs`

```csharp
namespace MBCNTR.Pipeline.Core;

using Microsoft.Extensions.Logging;
using MBCNTR.Pipeline.Core.Interfaces;
using MBCNTR.Pipeline.Core.Models;
using MBCNTR.Pipeline.Configuration.Models;
using System.Diagnostics;

/// <summary>
/// Orchestrates the execution of pipeline stages
/// </summary>
public class PipelineOrchestrator
{
    private readonly IEnumerable<IPipelineStage> _stages;
    private readonly ILogger<PipelineOrchestrator> _logger;
    private readonly IValidationService _validationService;
    
    public PipelineOrchestrator(
        IEnumerable<IPipelineStage> stages,
        ILogger<PipelineOrchestrator> logger,
        IValidationService validationService)
    {
        _stages = stages ?? throw new ArgumentNullException(nameof(stages));
        _logger = logger ?? throw new ArgumentNullException(nameof(logger));
        _validationService = validationService;
    }
    
    /// <summary>
    /// Execute the pipeline for a single job
    /// </summary>
    public async Task<PipelineResult> RunAsync(
        string jobId, 
        string clientId,
        CancellationToken cancellationToken = default)
    {
        var overallStopwatch = Stopwatch.StartNew();
        
        _logger.LogInformation(
            "Starting pipeline for Job={JobId}, Client={ClientId}", 
            jobId, clientId);
        
        PipelineContext? context = null;
        var executedStages = new List<IPipelineStage>();
        
        try
        {
            // 1. Initialize context
            context = await InitializeContextAsync(jobId, clientId, cancellationToken);
            
            // 2. Pre-flight validation for ALL stages
            await ValidateAllStagesAsync(context);
            
            // 3. Execute stages in order
            var orderedStages = _stages
                .Where(s => IsStageEnabled(s, context))
                .OrderBy(s => s.Order);
            
            foreach (var stage in orderedStages)
            {
                cancellationToken.ThrowIfCancellationRequested();
                
                var stageResult = await ExecuteStageAsync(stage, context);
                executedStages.Add(stage);
                
                if (!stageResult.IsSuccess)
                {
                    _logger.LogError(
                        "Stage {StageName} failed: {Error}", 
                        stage.StageName, stageResult.ErrorMessage);
                    
                    return PipelineResult.Failure(
                        stage.StageName, 
                        stageResult.ErrorMessage,
                        context.StageMetrics);
                }
            }
            
            // 4. Final validation (if enabled)
            if (context.ClientConfig.Validation.Enabled)
            {
                await RunFinalValidationAsync(context);
            }
            
            overallStopwatch.Stop();
            
            _logger.LogInformation(
                "Pipeline completed successfully in {Duration}ms", 
                overallStopwatch.ElapsedMilliseconds);
            
            return PipelineResult.Success(
                context.IntermediateFiles, 
                context.StageMetrics,
                overallStopwatch.Elapsed);
        }
        catch (OperationCanceledException)
        {
            _logger.LogWarning("Pipeline execution cancelled for Job={JobId}", jobId);
            return PipelineResult.Cancelled();
        }
        catch (Exception ex)
        {
            _logger.LogError(ex, "Unhandled exception in pipeline for Job={JobId}", jobId);
            return PipelineResult.Failure("Pipeline", ex.Message, context?.StageMetrics);
        }
        finally
        {
            // Cleanup executed stages (in reverse order)
            if (context != null)
            {
                await CleanupStagesAsync(executedStages, context);
            }
        }
    }
    
    private async Task<PipelineContext> InitializeContextAsync(
        string jobId, 
        string clientId, 
        CancellationToken cancellationToken)
    {
        _logger.LogDebug("Initializing pipeline context for Job={JobId}", jobId);
        
        // Load client configuration
        var configLoader = new ClientConfigurationLoader();
        var clientConfig = await configLoader.LoadAsync(clientId);
        
        // Resolve input file path
        var inputFile = Path.Combine(
            clientConfig.InputDirectory, 
            $"{jobId}.dat");
        
        if (!File.Exists(inputFile))
        {
            throw new FileNotFoundException(
                $"Input file not found: {inputFile}");
        }
        
        var context = new PipelineContext
        {
            ShortJobId = jobId,
            FullJobId = jobId, // TODO: Future job number lookup
            ShortClientId = clientId,
            FullClientId = clientConfig.FullClientId,
            InputFile = inputFile,
            OutputDirectory = Path.Combine(
                clientConfig.OutputDirectory, 
                jobId),
            ClientConfig = clientConfig,
            IntermediateFiles = new Dictionary<string, string>(),
            StageMetrics = new Dictionary<string, StageMetrics>(),
            CancellationToken = cancellationToken,
            StartTime = DateTime.UtcNow
        };
        
        // Ensure output directory exists
        Directory.CreateDirectory(context.OutputDirectory);
        
        return context;
    }
    
    private async Task ValidateAllStagesAsync(PipelineContext context)
    {
        _logger.LogDebug("Running pre-flight validation for all stages");
        
        var errors = new List<string>();
        
        foreach (var stage in _stages.OrderBy(s => s.Order))
        {
            if (!IsStageEnabled(stage, context))
                continue;
            
            var validationResult = await stage.ValidateAsync(context);
            
            if (!validationResult.IsValid)
            {
                errors.AddRange(validationResult.Errors);
            }
        }
        
        if (errors.Any())
        {
            throw new InvalidOperationException(
                $"Pipeline validation failed: {string.Join("; ", errors)}");
        }
    }
    
    private async Task<StageResult> ExecuteStageAsync(
        IPipelineStage stage, 
        PipelineContext context)
    {
        var stopwatch = Stopwatch.StartNew();
        
        _logger.LogInformation(
            "[{JobId}] Executing stage: {StageName}", 
            context.ShortJobId, stage.StageName);
        
        try
        {
            var result = await stage.ExecuteAsync(context);
            stopwatch.Stop();
            
            // Record metrics
            context.StageMetrics[stage.StageName] = new StageMetrics
            {
                StageName = stage.StageName,
                StartTime = DateTime.UtcNow.AddMilliseconds(-stopwatch.ElapsedMilliseconds),
                Duration = stopwatch.Elapsed,
                RecordsProcessed = result.RecordsProcessed,
                BytesProcessed = result.BytesProcessed,
                Status = result.IsSuccess ? "Success" : "Failed",
                ErrorMessage = result.ErrorMessage
            };
            
            if (result.IsSuccess)
            {
                _logger.LogInformation(
                    "[{JobId}] ✅ {StageName} completed in {Duration}ms - {Records} records, {Bytes} bytes",
                    context.ShortJobId,
                    stage.StageName,
                    stopwatch.ElapsedMilliseconds,
                    result.RecordsProcessed,
                    result.BytesProcessed);
            }
            
            return result;
        }
        catch (Exception ex)
        {
            stopwatch.Stop();
            
            _logger.LogError(
                ex, 
                "[{JobId}] ❌ {StageName} failed after {Duration}ms",
                context.ShortJobId,
                stage.StageName,
                stopwatch.ElapsedMilliseconds);
            
            return StageResult.Failure(ex.Message);
        }
    }
    
    private bool IsStageEnabled(IPipelineStage stage, PipelineContext context)
    {
        if (!context.ClientConfig.Stages.TryGetValue(
            stage.StageName, out var stageConfig))
        {
            // Stage not configured = enabled by default
            return true;
        }
        
        return stageConfig.Enabled;
    }
    
    private async Task RunFinalValidationAsync(PipelineContext context)
    {
        _logger.LogInformation(
            "[{JobId}] Running final parity validation", 
            context.ShortJobId);
        
        var validationResult = await _validationService.ValidateAsync(context);
        
        if (!validationResult.IsValid)
        {
            _logger.LogError(
                "[{JobId}] ❌ Parity validation failed: {Parity:F2}%",
                context.ShortJobId,
                validationResult.ParityPercentage);
            
            if (context.ClientConfig.Validation.FailOnMismatch)
            {
                throw new InvalidOperationException(
                    $"Parity check failed: {validationResult.ParityPercentage:F2}%");
            }
        }
        else
        {
            _logger.LogInformation(
                "[{JobId}] ✅ Parity validation: 100.00%", 
                context.ShortJobId);
        }
    }
    
    private async Task CleanupStagesAsync(
        IEnumerable<IPipelineStage> executedStages,
        PipelineContext context)
    {
        _logger.LogDebug("Running cleanup for executed stages");
        
        // Cleanup in reverse order
        foreach (var stage in executedStages.Reverse())
        {
            try
            {
                await stage.CleanupAsync(context);
            }
            catch (Exception ex)
            {
                _logger.LogWarning(
                    ex, 
                    "Cleanup failed for stage {StageName}", 
                    stage.StageName);
                // Don't throw - cleanup is best-effort
            }
        }
    }
}
```

### 3.3 StageBase Abstract Class

**Purpose**: Common functionality for all stages

**Location**: `MBCNTR.Pipeline.Stages/Common/StageBase.cs`

```csharp
namespace MBCNTR.Pipeline.Stages.Common;

using Microsoft.Extensions.Logging;
using MBCNTR.Pipeline.Core.Interfaces;
using MBCNTR.Pipeline.Core.Models;

/// <summary>
/// Base class for pipeline stages with common functionality
/// </summary>
public abstract class StageBase : IPipelineStage
{
    protected readonly ILogger Logger;
    
    protected StageBase(ILogger logger)
    {
        Logger = logger ?? throw new ArgumentNullException(nameof(logger));
    }
    
    public abstract string StageName { get; }
    public abstract int Order { get; }
    
    public virtual IReadOnlyList<string> Dependencies => Array.Empty<string>();
    
    /// <summary>
    /// Template method for stage execution
    /// </summary>
    public async Task<StageResult> ExecuteAsync(PipelineContext context)
    {
        try
        {
            // Pre-execution hook
            await OnBeforeExecuteAsync(context);
            
            // Main execution
            var result = await ExecuteCoreAsync(context);
            
            // Post-execution hook
            await OnAfterExecuteAsync(context, result);
            
            return result;
        }
        catch (Exception ex)
        {
            Logger.LogError(ex, "{StageName} execution failed", StageName);
            return StageResult.Failure(ex.Message);
        }
    }
    
    /// <summary>
    /// Core stage logic (to be implemented by derived classes)
    /// </summary>
    protected abstract Task<StageResult> ExecuteCoreAsync(PipelineContext context);
    
    /// <summary>
    /// Default validation: Check if required files exist
    /// </summary>
    public virtual Task<ValidationResult> ValidateAsync(PipelineContext context)
    {
        var errors = new List<string>();
        
        // Check if previous stage outputs are available
        foreach (var dependency in Dependencies)
        {
            if (!context.IntermediateFiles.ContainsKey(dependency))
            {
                errors.Add($"Missing required file from {dependency} stage");
            }
        }
        
        return Task.FromResult(
            errors.Any() 
                ? ValidationResult.Invalid(errors) 
                : ValidationResult.Valid());
    }
    
    /// <summary>
    /// Default cleanup: No action required
    /// </summary>
    public virtual Task CleanupAsync(PipelineContext context)
    {
        return Task.CompletedTask;
    }
    
    /// <summary>
    /// Hook: Before main execution
    /// </summary>
    protected virtual Task OnBeforeExecuteAsync(PipelineContext context)
    {
        Logger.LogDebug("{StageName} starting execution", StageName);
        return Task.CompletedTask;
    }
    
    /// <summary>
    /// Hook: After main execution
    /// </summary>
    protected virtual Task OnAfterExecuteAsync(
        PipelineContext context, 
        StageResult result)
    {
        Logger.LogDebug(
            "{StageName} finished execution with status: {Status}", 
            StageName, 
            result.IsSuccess ? "Success" : "Failed");
        return Task.CompletedTask;
    }
    
    /// <summary>
    /// Helper: Track intermediate file
    /// </summary>
    protected void TrackIntermediateFile(
        PipelineContext context, 
        string key, 
        string filePath)
    {
        context.IntermediateFiles[key] = filePath;
        Logger.LogDebug("Tracked intermediate file: {Key} = {Path}", key, filePath);
    }
}
```

---

## 4. Configuration System

### 4.1 Client Configuration Model

**Location**: `MBCNTR.Pipeline.Configuration/Models/ClientConfiguration.cs`

```csharp
namespace MBCNTR.Pipeline.Configuration.Models;

/// <summary>
/// Client-specific configuration
/// </summary>
public class ClientConfiguration
{
    /// <summary>
    /// Short client ID (e.g., "503")
    /// </summary>
    public string ShortClientId { get; set; } = string.Empty;
    
    /// <summary>
    /// Full client ID for processing (e.g., "2503")
    /// </summary>
    public string FullClientId { get; set; } = string.Empty;
    
    /// <summary>
    /// Display name for reporting
    /// </summary>
    public string DisplayName { get; set; } = string.Empty;
    
    /// <summary>
    /// Input record length in bytes
    /// </summary>
    public int InputRecordLength { get; set; }
    
    /// <summary>
    /// Output record length in bytes
    /// </summary>
    public int OutputRecordLength { get; set; }
    
    /// <summary>
    /// Input directory path (supports placeholders)
    /// </summary>
    public string InputDirectory { get; set; } = "./input";
    
    /// <summary>
    /// Output directory path (supports placeholders)
    /// </summary>
    public string OutputDirectory { get; set; } = "./output";
    
    /// <summary>
    /// DD file paths by type
    /// </summary>
    public Dictionary<string, string> DDFiles { get; set; } = new();
    
    /// <summary>
    /// Per-stage configuration
    /// </summary>
    public Dictionary<string, StageConfiguration> Stages { get; set; } = new();
    
    /// <summary>
    /// Validation settings
    /// </summary>
    public ValidationConfiguration Validation { get; set; } = new();
    
    /// <summary>
    /// Optional: Auto-detect client ID from input file
    /// </summary>
    public AutoDetectionConfiguration? AutoDetection { get; set; }
}

/// <summary>
/// Per-stage configuration
/// </summary>
public class StageConfiguration
{
    /// <summary>
    /// Whether this stage is enabled
    /// </summary>
    public bool Enabled { get; set; } = true;
    
    /// <summary>
    /// Stage-specific timeout
    /// </summary>
    public TimeSpan? Timeout { get; set; }
    
    /// <summary>
    /// Retry policy
    /// </summary>
    public RetryPolicy? RetryPolicy { get; set; }
    
    /// <summary>
    /// Stage-specific settings (extensible)
    /// </summary>
    public Dictionary<string, object> Settings { get; set; } = new();
}

/// <summary>
/// Retry policy configuration
/// </summary>
public class RetryPolicy
{
    public int MaxRetries { get; set; } = 0;
    public int DelayMilliseconds { get; set; } = 1000;
    public bool ExponentialBackoff { get; set; } = false;
}

/// <summary>
/// Validation configuration
/// </summary>
public class ValidationConfiguration
{
    /// <summary>
    /// Enable parity validation
    /// </summary>
    public bool Enabled { get; set; } = true;
    
    /// <summary>
    /// Path to expected output files (supports {jobId} placeholder)
    /// </summary>
    public string ExpectedOutputPath { get; set; } = string.Empty;
    
    /// <summary>
    /// Fail pipeline if parity < 100%
    /// </summary>
    public bool FailOnMismatch { get; set; } = false;
    
    /// <summary>
    /// Perform byte-level comparison
    /// </summary>
    public bool ByteLevelComparison { get; set; } = true;
    
    /// <summary>
    /// Files to validate (empty = all)
    /// </summary>
    public List<string> FilesToValidate { get; set; } = new();
}

/// <summary>
/// Auto-detection configuration
/// </summary>
public class AutoDetectionConfiguration
{
    public bool Enabled { get; set; } = false;
    public int ClientIdOffset { get; set; } = 0;
    public int ClientIdLength { get; set; } = 4;
    public string Encoding { get; set; } = "IBM037";
}
```

### 4.2 Client Configuration JSON Schema

**Location**: `config/clients/503/client.json`

```json
{
  "$schema": "../schemas/client-config.schema.json",
  "shortClientId": "503",
  "fullClientId": "2503",
  "displayName": "Client 503 - Monthly Billing",
  
  "inputRecordLength": 4000,
  "outputRecordLength": 1650,
  
  "inputDirectory": "/data/input",
  "outputDirectory": "/data/output",
  
  "ddFiles": {
    "input": "clients/503/schemas/mb1500.dd",
    "output": "clients/503/schemas/mb2000.dd",
    "container": "clients/503/schemas/container.dd"
  },
  
  "stages": {
    "Container": {
      "enabled": true,
      "timeout": "00:05:00",
      "settings": {
        "outputFormats": [".4300", ".dat.rectype", ".dat.total"],
        "keepIntermediateFiles": true
      }
    },
    "EBCDIC": {
      "enabled": true,
      "timeout": "00:10:00",
      "settings": {
        "charset": "IBM037",
        "splitRecords": true
      }
    },
    "KeyEnrichment": {
      "enabled": true,
      "timeout": "00:05:00",
      "retryPolicy": {
        "maxRetries": 3,
        "delayMilliseconds": 1000,
        "exponentialBackoff": false
      }
    },
    "MB2000": {
      "enabled": true,
      "timeout": "00:10:00",
      "settings": {
        "overridesFile": "clients/503/overrides/mb2000.overrides.json",
        "validateOutput": true
      }
    },
    "Validation": {
      "enabled": true,
      "timeout": "00:05:00"
    }
  },
  
  "validation": {
    "enabled": true,
    "expectedOutputPath": "/data/expected/{jobId}/",
    "failOnMismatch": false,
    "byteLevelComparison": true,
    "filesToValidate": [
      "p.set",
      "p.asc",
      "e.asc",
      "e.txt"
    ]
  },
  
  "autoDetection": {
    "enabled": false,
    "clientIdOffset": 0,
    "clientIdLength": 4,
    "encoding": "IBM037"
  }
}
```

### 4.3 DD File Format

**Location**: `config/clients/503/schemas/mb2000.dd`

**Format**: CSV with header

```csv
FieldName,Offset,Length,Type,DecimalPlaces
MB-FILLER-1,0,48,Text,0
MB-SEQ,48,4,Number,0
MB-TRAN-KEY,52,7,Number,0
MB-SSN,59,5,Packed Number,0
MB-CO-SSN,64,5,Packed Number,0
MB-PRIN-BAL,69,7,Packed Number,2
MB-INT-RATE,76,3,Packed Number,5
MB-TOTAL-AMOUNT-DUE,79,6,Packed Number,2
...
```

**Type Definitions**:
- `Text`: ASCII characters, no conversion
- `Number`: Display numeric (EBCDIC or ASCII digits)
- `Packed Number`: COMP-3 packed decimal
- `Mixed`: Binary data, preserve as-is

### 4.4 Override File Format

**Location**: `config/clients/503/overrides/mb2000.overrides.json`

```json
{
  "overrides": [
    {
      "targetField": "MB-TRAN-KEY",
      "source": "MB1100-TRAN-KEY",
      "sourceOffset": 1080,
      "sourceLength": 7,
      "transformation": "Copy"
    },
    {
      "targetField": "MB-LAST-YEAR-INT-PAID",
      "source": "MB1100-INT-PAID",
      "sourceOffset": 558,
      "sourceLength": 5,
      "transformation": "PackedDecimal"
    },
    {
      "targetField": "MB-CLIENT-ID",
      "source": "Constant",
      "constantValue": "2503",
      "transformation": "ConstantText"
    },
    {
      "targetField": "MB-BORR-PMT-DUE",
      "source": "MB-TOTAL-AMOUNT-DUE",
      "sourceOffset": 79,
      "sourceLength": 6,
      "transformation": "CopyWithinOutput"
    }
  ]
}
```

---

## 5. Pipeline Stages

### 5.1 Stage 1: Container Extraction

**Purpose**: Extract records from container file format

**Location**: `MBCNTR.Pipeline.Stages/ContainerStage.cs`

```csharp
namespace MBCNTR.Pipeline.Stages;

using MBCNTR.Pipeline.Stages.Common;
using MBCNTR.Pipeline.Core.Models;
using Microsoft.Extensions.Logging;

/// <summary>
/// Stage 1: Extract records from container format
/// Equivalent to: ncpcntr5v2.script
/// </summary>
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
        var inputFile = context.InputFile;
        var outputBaseName = Path.Combine(
            context.OutputDirectory,
            context.ShortJobId);
        
        // Output files
        var datFile = $"{outputBaseName}.dat";
        var file4300 = $"{outputBaseName}.4300";
        var recTypeFile = $"{outputBaseName}.dat.rectype";
        var totalFile = $"{outputBaseName}.dat.total";
        
        var recordCount = 0;
        var totalBytes = 0L;
        
        using (var input = File.OpenRead(inputFile))
        using (var outputDat = File.Create(datFile))
        using (var output4300 = File.Create(file4300))
        using (var outputRecType = File.Create(recTypeFile))
        {
            var buffer = new byte[context.ClientConfig.InputRecordLength];
            
            while (await ReadRecordAsync(input, buffer))
            {
                // Extract container metadata (first 4 bytes = length)
                var recordLength = BitConverter.ToInt32(buffer, 0);
                
                // Write to .dat (data only, skip 4-byte header)
                await outputDat.WriteAsync(buffer, 4, recordLength - 4);
                
                // Write to .4300 (full container record)
                await output4300.WriteAsync(buffer, 0, recordLength);
                
                // Write record type (byte at offset 4)
                outputRecType.WriteByte(buffer[4]);
                
                recordCount++;
                totalBytes += recordLength;
            }
        }
        
        // Write total file
        await File.WriteAllTextAsync(totalFile, $"{recordCount}\n{totalBytes}\n");
        
        // Track outputs
        TrackIntermediateFile(context, "dat", datFile);
        TrackIntermediateFile(context, "4300", file4300);
        TrackIntermediateFile(context, "dat.rectype", recTypeFile);
        TrackIntermediateFile(context, "dat.total", totalFile);
        
        return StageResult.Success(recordCount, totalBytes);
    }
    
    private async Task<bool> ReadRecordAsync(Stream input, byte[] buffer)
    {
        // Read 4-byte length prefix
        var lengthBuffer = new byte[4];
        var bytesRead = await input.ReadAsync(lengthBuffer, 0, 4);
        
        if (bytesRead == 0)
            return false; // EOF
        
        if (bytesRead < 4)
            throw new InvalidDataException("Incomplete record length");
        
        var recordLength = BitConverter.ToInt32(lengthBuffer, 0);
        
        // Copy length to buffer
        Array.Copy(lengthBuffer, buffer, 4);
        
        // Read remaining data
        var remainingBytes = recordLength - 4;
        bytesRead = await input.ReadAsync(buffer, 4, remainingBytes);
        
        if (bytesRead < remainingBytes)
            throw new InvalidDataException("Incomplete record data");
        
        return true;
    }
}
```

### 5.2 Stage 2: EBCDIC Conversion

**Purpose**: Convert EBCDIC to ASCII and split records

**Location**: `MBCNTR.Pipeline.Stages/EbcdicConversionStage.cs`

```csharp
namespace MBCNTR.Pipeline.Stages;

using MBCNTR.Pipeline.Stages.Common;
using MBCNTR.Pipeline.Core.Models;
using MBCNTR.Pipeline.Core.Interfaces;
using MBCNTR.Pipeline.Configuration.Loaders;
using Microsoft.Extensions.Logging;
using System.Text;

/// <summary>
/// Stage 2: Convert EBCDIC to ASCII
/// Equivalent to: mbcnvt0 + ncpsplitall
/// </summary>
public class EbcdicConversionStage : StageBase
{
    private readonly ISchemaLoader _schemaLoader;
    private readonly IFieldDecoder _ebcdicDecoder;
    
    public override string StageName => "EBCDIC";
    public override int Order => 2;
    public override IReadOnlyList<string> Dependencies => new[] { "dat" };
    
    public EbcdicConversionStage(
        ILogger<EbcdicConversionStage> logger,
        ISchemaLoader schemaLoader,
        IFieldDecoder ebcdicDecoder) 
        : base(logger)
    {
        _schemaLoader = schemaLoader;
        _ebcdicDecoder = ebcdicDecoder;
    }
    
    protected override async Task<StageResult> ExecuteCoreAsync(PipelineContext context)
    {
        var inputFile = context.IntermediateFiles["dat"];
        var outputBaseName = Path.Combine(
            context.OutputDirectory,
            context.ShortJobId);
        
        var datAscFile = $"{outputBaseName}.dat.asc";
        var datSecFile = $"{outputBaseName}.dat.asc.sec";
        
        // Load schema to know which fields to convert
        var schemaPath = context.ClientConfig.DDFiles["input"];
        var schema = await _schemaLoader.LoadAsync(schemaPath);
        
        var recordCount = 0;
        var totalBytes = 0L;
        
        using (var input = File.OpenRead(inputFile))
        using (var outputAsc = File.Create(datAscFile))
        using (var outputSec = File.Create(datSecFile))
        {
            var buffer = new byte[context.ClientConfig.InputRecordLength];
            var convertedBuffer = new byte[context.ClientConfig.InputRecordLength];
            
            while (await ReadRecordAsync(input, buffer))
            {
                // Convert EBCDIC fields to ASCII
                ConvertRecord(buffer, convertedBuffer, schema);
                
                // Write converted record
                await outputAsc.WriteAsync(convertedBuffer, 0, convertedBuffer.Length);
                
                // Extract security section (if applicable)
                var securityData = ExtractSecuritySection(convertedBuffer, schema);
                if (securityData != null)
                {
                    await outputSec.WriteAsync(securityData, 0, securityData.Length);
                }
                
                recordCount++;
                totalBytes += buffer.Length;
            }
        }
        
        // Track outputs
        TrackIntermediateFile(context, "dat.asc", datAscFile);
        TrackIntermediateFile(context, "dat.asc.sec", datSecFile);
        
        return StageResult.Success(recordCount, totalBytes);
    }
    
    private void ConvertRecord(
        byte[] input, 
        byte[] output, 
        CompiledSchema schema)
    {
        // Copy input to output first (for binary/packed fields)
        Array.Copy(input, output, input.Length);
        
        // Convert only Text and Number fields
        foreach (var field in schema.Fields)
        {
            if (field.Type == FieldType.Text || field.Type == FieldType.Number)
            {
                _ebcdicDecoder.DecodeField(
                    input, 
                    field.Offset, 
                    field.Length,
                    output,
                    field.Offset);
            }
            // Packed Number and Mixed: keep as-is
        }
    }
    
    private byte[]? ExtractSecuritySection(
        byte[] record, 
        CompiledSchema schema)
    {
        // TODO: Implement based on schema definition
        // For now, return null (no security section)
        return null;
    }
    
    private async Task<bool> ReadRecordAsync(Stream input, byte[] buffer)
    {
        var bytesRead = await input.ReadAsync(buffer, 0, buffer.Length);
        
        if (bytesRead == 0)
            return false; // EOF
        
        if (bytesRead < buffer.Length)
            throw new InvalidDataException("Incomplete record");
        
        return true;
    }
}
```

### 5.3 Stage 3: Key Enrichment

**Purpose**: Add transaction keys to records

**Location**: `MBCNTR.Pipeline.Stages/KeyEnrichmentStage.cs`

```csharp
namespace MBCNTR.Pipeline.Stages;

using MBCNTR.Pipeline.Stages.Common;
using MBCNTR.Pipeline.Core.Models;
using Microsoft.Extensions.Logging;
using System.Text;

/// <summary>
/// Stage 3: Enrich records with transaction keys
/// Equivalent to: cnpfilekeys
/// </summary>
public class KeyEnrichmentStage : StageBase
{
    public override string StageName => "KeyEnrichment";
    public override int Order => 3;
    public override IReadOnlyList<string> Dependencies => new[] { "dat.asc" };
    
    public KeyEnrichmentStage(ILogger<KeyEnrichmentStage> logger) 
        : base(logger)
    {
    }
    
    protected override async Task<StageResult> ExecuteCoreAsync(PipelineContext context)
    {
        var inputFile = context.IntermediateFiles["dat.asc"];
        var outputBaseName = Path.Combine(
            context.OutputDirectory,
            context.ShortJobId);
        
        var keyedFile = $"{outputBaseName}.dat.asc.11.1.p.keyed";
        
        var recordCount = 0;
        var totalBytes = 0L;
        
        using (var input = File.OpenRead(inputFile))
        using (var output = File.Create(keyedFile))
        {
            var buffer = new byte[context.ClientConfig.InputRecordLength];
            
            while (await ReadRecordAsync(input, buffer))
            {
                // Generate transaction key (7-digit sequence)
                var transactionKey = (recordCount + 1).ToString("D7");
                var keyBytes = Encoding.ASCII.GetBytes(transactionKey);
                
                // Append key at the end of record
                await output.WriteAsync(buffer, 0, buffer.Length);
                await output.WriteAsync(keyBytes, 0, keyBytes.Length);
                
                recordCount++;
                totalBytes += buffer.Length + keyBytes.Length;
            }
        }
        
        // Track output
        TrackIntermediateFile(context, "keyed", keyedFile);
        
        return StageResult.Success(recordCount, totalBytes);
    }
    
    private async Task<bool> ReadRecordAsync(Stream input, byte[] buffer)
    {
        var bytesRead = await input.ReadAsync(buffer, 0, buffer.Length);
        
        if (bytesRead == 0)
            return false;
        
        if (bytesRead < buffer.Length)
            throw new InvalidDataException("Incomplete record");
        
        return true;
    }
}
```

### 5.4 Stage 4: MB2000 Conversion

**Purpose**: Transform to MB2000 format with field mapping

**Location**: `MBCNTR.Pipeline.Stages/MB2000ConversionStage.cs`

```csharp
namespace MBCNTR.Pipeline.Stages;

using MBCNTR.Pipeline.Stages.Common;
using MBCNTR.Pipeline.Core.Models;
using MBCNTR.Pipeline.Core.Interfaces;
using Microsoft.Extensions.Logging;

/// <summary>
/// Stage 4: Convert to MB2000 format
/// Equivalent to: setmb2000.cbl
/// </summary>
public class MB2000ConversionStage : StageBase
{
    private readonly ISchemaLoader _schemaLoader;
    private readonly IFieldMapper _fieldMapper;
    
    public override string StageName => "MB2000";
    public override int Order => 4;
    public override IReadOnlyList<string> Dependencies => new[] { "keyed" };
    
    public MB2000ConversionStage(
        ILogger<MB2000ConversionStage> logger,
        ISchemaLoader schemaLoader,
        IFieldMapper fieldMapper) 
        : base(logger)
    {
        _schemaLoader = schemaLoader;
        _fieldMapper = fieldMapper;
    }
    
    protected override async Task<StageResult> ExecuteCoreAsync(PipelineContext context)
    {
        var inputFile = context.IntermediateFiles["keyed"];
        var outputBaseName = Path.Combine(
            context.OutputDirectory,
            context.ShortJobId);
        
        var pSetFile = $"{outputBaseName}p.set";
        var pAscFile = $"{outputBaseName}p.asc";
        var eAscFile = $"{outputBaseName}e.asc";
        var eTxtFile = $"{outputBaseName}e.txt";
        
        // Load schemas
        var inputSchema = await _schemaLoader.LoadAsync(
            context.ClientConfig.DDFiles["input"]);
        var outputSchema = await _schemaLoader.LoadAsync(
            context.ClientConfig.DDFiles["output"]);
        
        // Initialize field mapper with overrides
        var overridesPath = context.ClientConfig.Stages["MB2000"]
            .Settings["overridesFile"]?.ToString();
        await _fieldMapper.InitializeAsync(
            inputSchema, 
            outputSchema, 
            overridesPath);
        
        var recordCount = 0;
        var errorRecords = new List<(int sequence, byte[] data, string error)>();
        var totalBytes = 0L;
        
        using (var input = File.OpenRead(inputFile))
        using (var outputSet = File.Create(pSetFile))
        {
            var inputBuffer = new byte[context.ClientConfig.InputRecordLength + 7]; // +7 for key
            var outputBuffer = new byte[context.ClientConfig.OutputRecordLength];
            
            while (await ReadRecordAsync(input, inputBuffer))
            {
                recordCount++;
                
                try
                {
                    // Map fields from input to output
                    _fieldMapper.MapRecord(inputBuffer, outputBuffer, recordCount);
                    
                    // Write to p.set
                    await outputSet.WriteAsync(outputBuffer, 0, outputBuffer.Length);
                    
                    totalBytes += outputBuffer.Length;
                }
                catch (Exception ex)
                {
                    Logger.LogWarning(
                        "Record {RecordNum} mapping failed: {Error}", 
                        recordCount, ex.Message);
                    
                    errorRecords.Add((recordCount, (byte[])outputBuffer.Clone(), ex.Message));
                }
            }
        }
        
        // Split into p.asc (good) and e.asc (errors)
        await SplitGoodAndErrorRecordsAsync(
            pSetFile, pAscFile, eAscFile, eTxtFile, 
            errorRecords, context);
        
        // Track outputs
        TrackIntermediateFile(context, "p.set", pSetFile);
        TrackIntermediateFile(context, "p.asc", pAscFile);
        TrackIntermediateFile(context, "e.asc", eAscFile);
        TrackIntermediateFile(context, "e.txt", eTxtFile);
        
        return StageResult.Success(recordCount, totalBytes);
    }
    
    private async Task SplitGoodAndErrorRecordsAsync(
        string pSetFile,
        string pAscFile,
        string eAscFile,
        string eTxtFile,
        List<(int sequence, byte[] data, string error)> errorRecords,
        PipelineContext context)
    {
        if (errorRecords.Count == 0)
        {
            // No errors: p.asc = p.set
            File.Copy(pSetFile, pAscFile, overwrite: true);
            return;
        }
        
        // TODO: Implement error record splitting
        // For now, just copy p.set to p.asc
        File.Copy(pSetFile, pAscFile, overwrite: true);
    }
    
    private async Task<bool> ReadRecordAsync(Stream input, byte[] buffer)
    {
        var bytesRead = await input.ReadAsync(buffer, 0, buffer.Length);
        
        if (bytesRead == 0)
            return false;
        
        if (bytesRead < buffer.Length)
            throw new InvalidDataException("Incomplete record");
        
        return true;
    }
}
```

### 5.5 Stage 5: Validation

**Purpose**: Compare output with expected files

**Location**: `MBCNTR.Pipeline.Stages/ValidationStage.cs`

```csharp
namespace MBCNTR.Pipeline.Stages;

using MBCNTR.Pipeline.Stages.Common;
using MBCNTR.Pipeline.Core.Models;
using MBCNTR.Pipeline.Core.Interfaces;
using Microsoft.Extensions.Logging;

/// <summary>
/// Stage 5: Validate output against expected files
/// </summary>
public class ValidationStage : StageBase
{
    private readonly IValidationService _validationService;
    
    public override string StageName => "Validation";
    public override int Order => 5;
    
    public ValidationStage(
        ILogger<ValidationStage> logger,
        IValidationService validationService) 
        : base(logger)
    {
        _validationService = validationService;
    }
    
    protected override async Task<StageResult> ExecuteCoreAsync(PipelineContext context)
    {
        if (!context.ClientConfig.Validation.Enabled)
        {
            Logger.LogInformation("Validation disabled, skipping");
            return StageResult.Success(0, 0);
        }
        
        var result = await _validationService.ValidateAsync(context);
        
        if (!result.IsValid)
        {
            Logger.LogWarning(
                "Parity check: {Parity:F2}%, Differences: {Count}",
                result.ParityPercentage,
                result.Differences.Count);
            
            if (context.ClientConfig.Validation.FailOnMismatch)
            {
                return StageResult.Failure(
                    $"Parity check failed: {result.ParityPercentage:F2}%");
            }
        }
        else
        {
            Logger.LogInformation("Parity check: 100.00% ✅");
        }
        
        return StageResult.Success(result.FilesValidated, 0);
    }
}
```

---

## 6. Data Models

### 6.1 PipelineContext

**Location**: `MBCNTR.Pipeline.Core/Models/PipelineContext.cs`

```csharp
namespace MBCNTR.Pipeline.Core.Models;

using MBCNTR.Pipeline.Configuration.Models;

/// <summary>
/// Context passed through all pipeline stages
/// </summary>
public class PipelineContext
{
    // Identifiers
    public string ShortJobId { get; set; } = string.Empty;
    public string FullJobId { get; set; } = string.Empty;
    public string ShortClientId { get; set; } = string.Empty;
    public string FullClientId { get; set; } = string.Empty;
    
    // File paths
    public string InputFile { get; set; } = string.Empty;
    public string OutputDirectory { get; set; } = string.Empty;
    
    // Tracking
    public Dictionary<string, string> IntermediateFiles { get; set; } = new();
    public Dictionary<string, StageMetrics> StageMetrics { get; set; } = new();
    
    // Configuration
    public ClientConfiguration ClientConfig { get; set; } = null!;
    
    // Execution control
    public CancellationToken CancellationToken { get; set; }
    public DateTime StartTime { get; set; }
    
    // Optional: Custom data bag for stages
    public Dictionary<string, object> CustomData { get; set; } = new();
}
```

### 6.2 StageResult

**Location**: `MBCNTR.Pipeline.Core/Models/StageResult.cs`

```csharp
namespace MBCNTR.Pipeline.Core.Models;

/// <summary>
/// Result of a single stage execution
/// </summary>
public class StageResult
{
    public bool IsSuccess { get; init; }
    public string? ErrorMessage { get; init; }
    public long RecordsProcessed { get; init; }
    public long BytesProcessed { get; init; }
    public Dictionary<string, object> Metadata { get; init; } = new();
    
    public static StageResult Success(
        long recordsProcessed = 0, 
        long bytesProcessed = 0)
    {
        return new StageResult
        {
            IsSuccess = true,
            RecordsProcessed = recordsProcessed,
            BytesProcessed = bytesProcessed
        };
    }
    
    public static StageResult Failure(string errorMessage)
    {
        return new StageResult
        {
            IsSuccess = false,
            ErrorMessage = errorMessage
        };
    }
}
```

### 6.3 PipelineResult

**Location**: `MBCNTR.Pipeline.Core/Models/PipelineResult.cs`

```csharp
namespace MBCNTR.Pipeline.Core.Models;

/// <summary>
/// Overall pipeline execution result
/// </summary>
public class PipelineResult
{
    public bool IsSuccess { get; init; }
    public string? FailedStage { get; init; }
    public string? ErrorMessage { get; init; }
    public Dictionary<string, string> OutputFiles { get; init; } = new();
    public Dictionary<string, StageMetrics>? StageMetrics { get; init; }
    public TimeSpan TotalDuration { get; init; }
    public bool WasCancelled { get; init; }
    
    public static PipelineResult Success(
        Dictionary<string, string> outputFiles,
        Dictionary<string, StageMetrics> stageMetrics,
        TimeSpan duration)
    {
        return new PipelineResult
        {
            IsSuccess = true,
            OutputFiles = outputFiles,
            StageMetrics = stageMetrics,
            TotalDuration = duration
        };
    }
    
    public static PipelineResult Failure(
        string failedStage,
        string errorMessage,
        Dictionary<string, StageMetrics>? stageMetrics = null)
    {
        return new PipelineResult
        {
            IsSuccess = false,
            FailedStage = failedStage,
            ErrorMessage = errorMessage,
            StageMetrics = stageMetrics
        };
    }
    
    public static PipelineResult Cancelled()
    {
        return new PipelineResult
        {
            IsSuccess = false,
            WasCancelled = true,
            ErrorMessage = "Pipeline execution was cancelled"
        };
    }
}
```

### 6.4 ValidationResult

**Location**: `MBCNTR.Pipeline.Core/Models/ValidationResult.cs`

```csharp
namespace MBCNTR.Pipeline.Core.Models;

/// <summary>
/// Result of validation (pre-flight or parity check)
/// </summary>
public class ValidationResult
{
    public bool IsValid { get; init; }
    public List<string> Errors { get; init; } = new();
    public double ParityPercentage { get; init; }
    public int FilesValidated { get; init; }
    public List<ParityDifference> Differences { get; init; } = new();
    
    public static ValidationResult Valid()
    {
        return new ValidationResult
        {
            IsValid = true,
            ParityPercentage = 100.0
        };
    }
    
    public static ValidationResult Invalid(List<string> errors)
    {
        return new ValidationResult
        {
            IsValid = false,
            Errors = errors
        };
    }
}

public class ParityDifference
{
    public string FileName { get; set; } = string.Empty;
    public long Position { get; set; }
    public byte Expected { get; set; }
    public byte Actual { get; set; }
    public string? FieldName { get; set; }
}
```

### 6.5 StageMetrics

**Location**: `MBCNTR.Pipeline.Core/Models/StageMetrics.cs`

```csharp
namespace MBCNTR.Pipeline.Core.Models;

/// <summary>
/// Performance metrics for a stage
/// </summary>
public class StageMetrics
{
    public string StageName { get; set; } = string.Empty;
    public DateTime StartTime { get; set; }
    public TimeSpan Duration { get; set; }
    public long RecordsProcessed { get; set; }
    public long BytesProcessed { get; set; }
    public string Status { get; set; } = string.Empty;
    public string? ErrorMessage { get; set; }
    
    public double RecordsPerSecond => 
        Duration.TotalSeconds > 0 
            ? RecordsProcessed / Duration.TotalSeconds 
            : 0;
    
    public double MegabytesPerSecond =>
        Duration.TotalSeconds > 0
            ? (BytesProcessed / 1024.0 / 1024.0) / Duration.TotalSeconds
            : 0;
}
```

---

## 7. Error Handling & Logging

### 7.1 Exception Hierarchy

```csharp
// Base pipeline exception
public class PipelineException : Exception
{
    public string? StageName { get; init; }
    
    public PipelineException(string message) : base(message) { }
    public PipelineException(string message, Exception inner) : base(message, inner) { }
}

// Configuration errors
public class ConfigurationException : PipelineException
{
    public ConfigurationException(string message) : base(message) { }
}

// Stage-specific errors
public class StageException : PipelineException
{
    public StageException(string stageName, string message) 
        : base(message)
    {
        StageName = stageName;
    }
    
    public StageException(string stageName, string message, Exception inner) 
        : base(message, inner)
    {
        StageName = stageName;
    }
}

// Validation errors
public class ValidationException : PipelineException
{
    public ValidationException(string message) : base(message) { }
}

// Data processing errors
public class DataProcessingException : PipelineException
{
    public long RecordNumber { get; init; }
    public long ByteOffset { get; init; }
    
    public DataProcessingException(string message, long recordNumber) 
        : base(message)
    {
        RecordNumber = recordNumber;
    }
}
```

### 7.2 Logging Configuration

**Location**: `MBCNTR.Pipeline.Host/appsettings.json`

```json
{
  "Serilog": {
    "Using": ["Serilog.Sinks.Console", "Serilog.Sinks.File"],
    "MinimumLevel": {
      "Default": "Information",
      "Override": {
        "Microsoft": "Warning",
        "System": "Warning"
      }
    },
    "WriteTo": [
      {
        "Name": "Console",
        "Args": {
          "outputTemplate": "[{Timestamp:HH:mm:ss} {Level:u3}] [{SourceContext}] {Message:lj}{NewLine}{Exception}"
        }
      },
      {
        "Name": "File",
        "Args": {
          "path": "logs/pipeline-.log",
          "rollingInterval": "Day",
          "outputTemplate": "{Timestamp:yyyy-MM-dd HH:mm:ss.fff zzz} [{Level:u3}] [{SourceContext}] {Message:lj}{NewLine}{Exception}",
          "retainedFileCountLimit": 30
        }
      },
      {
        "Name": "File",
        "Args": {
          "path": "logs/pipeline-errors-.log",
          "rollingInterval": "Day",
          "restrictedToMinimumLevel": "Error",
          "outputTemplate": "{Timestamp:yyyy-MM-dd HH:mm:ss.fff zzz} [{Level:u3}] [{SourceContext}] {Message:lj}{NewLine}{Exception}"
        }
      }
    ],
    "Enrich": ["FromLogContext", "WithMachineName", "WithThreadId"]
  }
}
```

### 7.3 Structured Logging Examples

```csharp
// Stage start
_logger.LogInformation(
    "[{JobId}] Stage {StageName} started",
    context.ShortJobId, StageName);

// Record processing
_logger.LogDebug(
    "[{JobId}] Processing record {RecordNum}/{TotalRecords}",
    context.ShortJobId, currentRecord, totalRecords);

// Stage completion
_logger.LogInformation(
    "[{JobId}] ✅ {StageName} completed: {Records} records in {Duration}ms",
    context.ShortJobId, StageName, recordCount, elapsed);

// Warnings
_logger.LogWarning(
    "[{JobId}] Record {RecordNum} has invalid data at field {FieldName}",
    context.ShortJobId, recordNumber, fieldName);

// Errors
_logger.LogError(
    ex,
    "[{JobId}] ❌ {StageName} failed at record {RecordNum}",
    context.ShortJobId, StageName, recordNumber);

// Parity check
_logger.LogInformation(
    "[{JobId}] Parity check: {Parity:F2}% ({Matches}/{Total} bytes)",
    context.ShortJobId, parityPercent, matches, total);
```

---

## 8. Deployment Architecture

### 8.1 Deployment Options

#### Option A: Standalone Executable
```bash
# Publish self-contained
dotnet publish -c Release -r linux-x64 --self-contained

# Deploy to server
/opt/mbcntr-pipeline/
├── MBCNTR.Pipeline.Host        # Executable
├── config/                     # Configuration files
├── logs/                       # Log files
└── data/
    ├── input/                  # Input files
    └── output/                 # Output files
```

#### Option B: Docker Container
```dockerfile
# Dockerfile
FROM mcr.microsoft.com/dotnet/runtime:8.0 AS base
WORKDIR /app

FROM mcr.microsoft.com/dotnet/sdk:8.0 AS build
WORKDIR /src
COPY ["MBCNTR.Pipeline.sln", "./"]
COPY ["MBCNTR.Pipeline.Host/*.csproj", "MBCNTR.Pipeline.Host/"]
# ... copy other projects
RUN dotnet restore
COPY . .
RUN dotnet build -c Release -o /app/build

FROM build AS publish
RUN dotnet publish -c Release -o /app/publish

FROM base AS final
WORKDIR /app
COPY --from=publish /app/publish .

# Mount points for config and data
VOLUME ["/app/config", "/app/data"]

ENTRYPOINT ["dotnet", "MBCNTR.Pipeline.Host.dll"]
```

```bash
# Build image
docker build -t mbcntr-pipeline:1.0 .

# Run container
docker run -d \
  --name mbcntr-pipeline \
  -v /path/to/config:/app/config \
  -v /path/to/data:/app/data \
  mbcntr-pipeline:1.0 run --job 69172 --client 503
```

#### Option C: Systemd Service
```ini
# /etc/systemd/system/mbcntr-pipeline.service
[Unit]
Description=MBCNTR Pipeline Service
After=network.target

[Service]
Type=notify
User=mbcntr
WorkingDirectory=/opt/mbcntr-pipeline
ExecStart=/opt/mbcntr-pipeline/MBCNTR.Pipeline.Host watch --input /data/input
Restart=always
RestartSec=10

[Install]
WantedBy=multi-user.target
```

### 8.2 CLI Commands

**Location**: `MBCNTR.Pipeline.Host/Program.cs`

```csharp
using System.CommandLine;
using Microsoft.Extensions.DependencyInjection;
using Microsoft.Extensions.Logging;
using Serilog;

var rootCommand = new RootCommand("MBCNTR Pipeline - Modernized batch processing");

// run command
var runCommand = new Command("run", "Execute pipeline for a single job");
var jobOption = new Option<string>(
    "--job", 
    description: "Job ID (5 digits)")
{ IsRequired = true };
var clientOption = new Option<string>(
    "--client", 
    description: "Client ID")
{ IsRequired = true };

runCommand.AddOption(jobOption);
runCommand.AddOption(clientOption);
runCommand.SetHandler(async (string job, string client) =>
{
    var orchestrator = serviceProvider.GetRequiredService<PipelineOrchestrator>();
    var result = await orchestrator.RunAsync(job, client);
    
    if (result.IsSuccess)
    {
        Console.WriteLine($"✅ Pipeline completed successfully");
        Console.WriteLine($"   Duration: {result.TotalDuration}");
        return 0;
    }
    else
    {
        Console.WriteLine($"❌ Pipeline failed at stage: {result.FailedStage}");
        Console.WriteLine($"   Error: {result.ErrorMessage}");
        return 1;
    }
}, jobOption, clientOption);

// batch command
var batchCommand = new Command("batch", "Process multiple jobs from a list");
var batchFileOption = new Option<FileInfo>(
    "--batch-file",
    description: "File containing job IDs (one per line)")
{ IsRequired = true };

batchCommand.AddOption(batchFileOption);
batchCommand.AddOption(clientOption);
// ... batch handler implementation

// validate command
var validateCommand = new Command("validate", "Validate configuration");
validateCommand.AddOption(clientOption);
// ... validate handler implementation

// watch command
var watchCommand = new Command("watch", "Watch a folder for new input files");
var inputDirOption = new Option<DirectoryInfo>(
    "--input",
    description: "Input directory to watch")
{ IsRequired = true };
watchCommand.AddOption(inputDirOption);
watchCommand.AddOption(clientOption);
// ... watch handler implementation

rootCommand.AddCommand(runCommand);
rootCommand.AddCommand(batchCommand);
rootCommand.AddCommand(validateCommand);
rootCommand.AddCommand(watchCommand);

return await rootCommand.InvokeAsync(args);
```

### 8.3 Usage Examples

```bash
# Single job execution
./MBCNTR.Pipeline.Host run --job 69172 --client 503

# Batch processing
./MBCNTR.Pipeline.Host batch --batch-file jobs.txt --client 503

# Validate configuration
./MBCNTR.Pipeline.Host validate --client 503

# Watch folder mode (daemon)
./MBCNTR.Pipeline.Host watch --input /data/input --client 503

# With logging level override
./MBCNTR.Pipeline.Host run --job 69172 --client 503 --log-level Debug

# Docker execution
docker run -v $(pwd)/config:/app/config -v $(pwd)/data:/app/data \
  mbcntr-pipeline:1.0 run --job 69172 --client 503
```

---

## 9. Implementation Phases

### Phase 1: Foundation (Week 1)
**Goal**: Core framework and infrastructure

**Tasks**:
1. Create solution structure with all projects
2. Implement core interfaces (`IPipelineStage`, `ISchemaLoader`, etc.)
3. Build `PipelineOrchestrator` with basic execution flow
4. Implement configuration models and loaders
5. Setup logging with Serilog
6. Create CLI host with basic commands

**Deliverables**:
- Runnable CLI application (stub stages)
- Configuration system working
- Logging to console and files
- Unit tests for core components

### Phase 2: Data Processing (Week 2)
**Goal**: Low-level data operations

**Tasks**:
1. Implement EBCDIC decoder/encoder
2. Implement packed decimal decoder/encoder
3. Implement binary decoder/encoder
4. Build DD file parser
5. Create schema compiler (DD → Runtime schema)
6. Implement generic field mapper

**Deliverables**:
- All decoders/encoders tested against legacy data
- DD file parsing validated
- Field mapper working with simple test cases

### Phase 3: Stage Implementations (Week 3-4)
**Goal**: Complete all pipeline stages

**Tasks**:
1. Implement Container stage
2. Implement EBCDIC Conversion stage
3. Implement Key Enrichment stage
4. Implement MB2000 Conversion stage
5. Implement Validation stage
6. Port existing field mapping logic
7. Port override system

**Deliverables**:
- All stages functional
- Integration tests passing
- Sample client config (503) working

### Phase 4: Validation & Testing (Week 5)
**Goal**: 100% parity with legacy

**Tasks**:
1. Run full pipeline on test jobs (69172, 80147, 80299, 80362)
2. Compare outputs byte-by-byte
3. Fix discrepancies
4. Add comprehensive test suite
5. Performance benchmarking
6. Load testing

**Deliverables**:
- 100% parity on all test jobs
- Test coverage > 80%
- Performance report

### Phase 5: Production Readiness (Week 6)
**Goal**: Deploy to production

**Tasks**:
1. Create deployment packages
2. Write operations documentation
3. Create monitoring dashboards
4. Setup alerting
5. Conduct UAT with business team
6. Production deployment

**Deliverables**:
- Production deployment successful
- Operations runbook complete
- Monitoring and alerting active

---

## 10. Migration Strategy

### 10.1 From Current Codebase

**What to Keep**:
- ✅ All decoder/encoder logic (EBCDIC, Packed Decimal, Binary)
- ✅ Schema definitions (DD files, JSON schemas)
- ✅ Override configurations
- ✅ Test data and expected outputs
- ✅ Business logic from `MB2000FieldMapper.cs`

**What to Refactor**:
- 🔄 Extract stage logic from `PipelineOrchestrator.cs` into separate stage classes
- 🔄 Generalize configuration loading (currently job-specific paths)
- 🔄 Separate concerns (orchestration vs data processing)

**What to Rebuild**:
- 🆕 CLI entry point (currently basic console app)
- 🆕 Configuration system (currently hardcoded paths)
- 🆕 Validation framework (currently script-based)
- 🆕 Logging infrastructure (currently Console.WriteLine)

### 10.2 Migration Steps

1. **Create new solution structure** (parallel to existing)
2. **Copy reusable components** (decoders, encoders, schema models)
3. **Implement one stage at a time**, validating parity
4. **Port test cases** from `MBCNTR2503.Modernizer/tests`
5. **Run side-by-side** comparison with legacy for validation
6. **Switch over** once 100% parity achieved

### 10.3 Coexistence Strategy

```
/Users/vshanmu/3OSG/
├── MBCNTR2503.Modernizer/          # Current implementation (keep for reference)
│   └── ...
├── MBCNTR.Pipeline/                # New implementation
│   └── ...
└── migration/
    ├── comparison-scripts/         # Compare old vs new outputs
    └── migration-tests/            # Validation tests
```

---

## 11. Testing Strategy

### 11.1 Unit Tests

```csharp
// Example: Test EBCDIC decoder
[Fact]
public void EbcdicDecoder_Should_Convert_Hello_Correctly()
{
    // Arrange
    var decoder = new EbcdicDecoder();
    var ebcdicBytes = new byte[] { 0xC8, 0x85, 0x93, 0x93, 0x96 }; // "Hello"
    var output = new byte[5];
    
    // Act
    decoder.DecodeField(ebcdicBytes, 0, 5, output, 0);
    
    // Assert
    var result = Encoding.ASCII.GetString(output);
    Assert.Equal("Hello", result);
}

// Example: Test packed decimal
[Fact]
public void PackedDecimalDecoder_Should_Decode_Positive_Value()
{
    // Arrange
    var decoder = new PackedDecimalDecoder();
    var packedBytes = new byte[] { 0x12, 0x34, 0x5C }; // +12345
    
    // Act
    var result = decoder.Decode(packedBytes, decimalPlaces: 2);
    
    // Assert
    Assert.Equal(123.45m, result);
}

// Example: Test stage validation
[Fact]
public async Task ContainerStage_Validate_Should_Fail_When_InputFile_Missing()
{
    // Arrange
    var stage = new ContainerStage(Mock.Of<ILogger<ContainerStage>>());
    var context = new PipelineContext
    {
        InputFile = "/non/existent/file.dat"
    };
    
    // Act
    var result = await stage.ValidateAsync(context);
    
    // Assert
    Assert.False(result.IsValid);
    Assert.Contains("not found", result.Errors[0]);
}
```

### 11.2 Integration Tests

```csharp
// Example: Full pipeline test
[Fact]
public async Task Pipeline_Should_Process_Job69172_With_100Percent_Parity()
{
    // Arrange
    var orchestrator = CreateOrchestrator();
    var jobId = "69172";
    var clientId = "503";
    
    // Act
    var result = await orchestrator.RunAsync(jobId, clientId);
    
    // Assert
    Assert.True(result.IsSuccess);
    
    // Validate parity
    var expectedFile = $"/expected/{jobId}/{jobId}p.set";
    var actualFile = result.OutputFiles["p.set"];
    
    var parity = CompareFiles(expectedFile, actualFile);
    Assert.Equal(100.0, parity, precision: 2);
}
```

### 11.3 Test Data

```
MBCNTR.Pipeline.Tests/TestData/
├── 69172/
│   ├── input/
│   │   └── 69172.dat
│   └── expected/
│       ├── 69172.4300
│       ├── 69172.dat.asc
│       ├── 69172p.set
│       └── ...
├── 80147/
│   └── ...
└── schemas/
    ├── mb1500.dd
    └── mb2000.dd
```

---

## 12. Appendices

### Appendix A: Field Type Reference

| Type | COBOL | Description | Decoder | Encoder |
|------|-------|-------------|---------|---------|
| Text | PIC X(n) | ASCII/EBCDIC characters | EbcdicDecoder | AsciiEncoder |
| Number | PIC 9(n) | Display numeric | NumericDecoder | NumericEncoder |
| Packed Number | PIC S9(n)V99 COMP-3 | Packed decimal | PackedDecimalDecoder | PackedDecimalEncoder |
| Binary | PIC S9(n) COMP | Binary integer | BinaryDecoder | BinaryEncoder |
| Mixed | (varies) | Mixed binary/text | (preserve bytes) | (preserve bytes) |

### Appendix B: Configuration Placeholders

| Placeholder | Description | Example |
|-------------|-------------|---------|
| `{jobId}` | Short job ID (5 digits) | `69172` |
| `{fullJobId}` | Full job ID (7 digits) | `2169172` |
| `{clientId}` | Short client ID | `503` |
| `{fullClientId}` | Full client ID | `2503` |
| `{date}` | Current date (YYYYMMDD) | `20250930` |
| `{timestamp}` | Unix timestamp | `1727702400` |

### Appendix C: Performance Targets

| Metric | Target | Measurement |
|--------|--------|-------------|
| Records/sec | > 10,000 | Stage 4 (MB2000 conversion) |
| Total pipeline | < 30 seconds | Job with 1,000 records |
| Memory usage | < 500 MB | Entire pipeline |
| Startup time | < 2 seconds | CLI to first stage |

### Appendix D: Glossary

- **Container**: Wrapper format for input files with length prefixes
- **DD File**: Data Dictionary file defining field layout (CSV format)
- **EBCDIC**: Extended Binary Coded Decimal Interchange Code (mainframe encoding)
- **Keyed**: Record with appended transaction key (7 digits)
- **MB1100/MB1500**: Input record format
- **MB2000**: Output record format
- **Packed Decimal**: COMP-3 format, 2 digits per byte with sign nibble
- **Parity**: Byte-for-byte match percentage with expected output
- **Stage**: Independent pipeline step performing a specific transformation

---

## Document Change History

| Version | Date | Author | Changes |
|---------|------|--------|---------|
| 1.0 | 2025-09-30 | Architecture Team | Initial document |

---

**END OF TECHNICAL DESIGN DOCUMENT**
