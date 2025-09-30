# MBCNTR Pipeline - Modernization Project

**Version:** 1.0  
**Status:** Ready for Implementation  
**Date:** September 30, 2025  

---

## 📋 Overview

The **MBCNTR Pipeline** is a modern, configuration-driven batch processing system that replaces legacy COBOL shell scripts for mainframe billing data transformation.

### What It Does

Transforms mainframe billing data through a multi-stage pipeline:

```
Input (.dat)  →  Container  →  EBCDIC  →  Keys  →  MB2000  →  Output (.set, .asc, .txt)
   EBCDIC           Extract      ASCII    Enrich   Transform     Validated
```

### Why This Matters

✅ **100% Parity**: Byte-for-byte compatibility with legacy system  
✅ **Zero Hardcoding**: All logic in configuration files  
✅ **Multi-Client**: Single codebase supports all clients  
✅ **Maintainable**: Clean architecture, well-tested  
✅ **Observable**: Comprehensive logging and metrics  

---

## 🚀 Quick Start

### For Users (Running the Pipeline)

```bash
# Single job
./MBCNTR.Pipeline.Host run --job 69172 --client 503

# Batch processing
./MBCNTR.Pipeline.Host batch --batch-file jobs.txt --client 503

# Watch folder (daemon mode)
./MBCNTR.Pipeline.Host watch --input /data/input --client 503
```

### For Administrators (Adding a Client)

1. Create client directory: `config/clients/{clientId}/`
2. Add `client.json` configuration
3. Add DD files (data dictionaries)
4. Add override file (if needed)
5. Validate: `./MBCNTR.Pipeline.Host validate --client {clientId}`

See: [Configuration Reference Guide](./CONFIG-REFERENCE.md)

### For Developers (Building & Testing)

```bash
# Build
dotnet build MBCNTR.Pipeline.sln

# Run tests
dotnet test

# Run single job (dev)
cd MBCNTR.Pipeline/MBCNTR.Pipeline.Host
dotnet run -- run --job 69172 --client 503
```

See: [Implementation Guide](./IMPLEMENTATION-GUIDE.md)

---

## 📚 Documentation

| Document | Audience | Purpose |
|----------|----------|---------|
| [Technical Design Document](./TECHNICAL-DESIGN-DOCUMENT.md) | Architects, Developers | Complete system design, architecture, and component specifications |
| [Implementation Guide](./IMPLEMENTATION-GUIDE.md) | Developers | Step-by-step coding guide, best practices, and examples |
| [Configuration Reference](./CONFIG-REFERENCE.md) | Admins, DevOps | Configuration file formats, parameters, and examples |
| [Design Validation](./design-validation.md) | Stakeholders | Requirements compliance analysis |
| This README | Everyone | Project overview and quick links |

---

## 🏗️ Architecture

### High-Level Design

```
┌─────────────────────────────────────────────────┐
│           CLI Host Application                  │
│     (Command-line interface, DI setup)          │
└────────────────────┬────────────────────────────┘
                     │
                     ▼
┌─────────────────────────────────────────────────┐
│          Pipeline Orchestrator                  │
│  • Stage execution  • Error handling            │
│  • Validation       • Metrics                   │
└────────────────────┬────────────────────────────┘
                     │
        ┌────────────┼────────────┐
        │            │            │
        ▼            ▼            ▼
   ┌────────┐  ┌────────┐  ┌────────┐
   │Stage 1 │→ │Stage 2 │→ │Stage 3 │→ ...
   └────────┘  └────────┘  └────────┘
        │            │            │
        └────────────┴────────────┘
                     │
                     ▼
        ┌─────────────────────────┐
        │  Configuration Layer    │
        │  • DD Files (CSV)       │
        │  • Overrides (JSON)     │
        │  • Client Settings      │
        └─────────────────────────┘
```

### Pipeline Stages

| Order | Stage | Purpose | Legacy Equivalent |
|-------|-------|---------|-------------------|
| 1 | Container | Extract records from container format | `ncpcntr5v2.script` |
| 2 | EBCDIC | Convert EBCDIC → ASCII | `mbcnvt0` + `ncpsplitall` |
| 3 | KeyEnrichment | Add transaction keys | `cnpfilekeys` |
| 4 | MB2000 | Transform to MB2000 format | `setmb2000.cbl` |
| 5 | Validation | Verify output parity | (manual comparison) |

### Technology Stack

- **.NET 8.0** (LTS) - Runtime
- **C# 12** - Language
- **Serilog** - Logging
- **System.CommandLine** - CLI framework
- **xUnit + FluentAssertions + Moq** - Testing

---

## 📁 Project Structure

```
MBCNTR.Pipeline/
│
├── MBCNTR.Pipeline.Core/              # Interfaces, orchestration, models
├── MBCNTR.Pipeline.Configuration/     # Config loading, DD parsing
├── MBCNTR.Pipeline.Stages/            # Stage implementations
├── MBCNTR.Pipeline.DataProcessing/    # Decoders, encoders, field mapping
├── MBCNTR.Pipeline.Infrastructure/    # Logging, file I/O, validation
├── MBCNTR.Pipeline.Host/              # CLI application
└── MBCNTR.Pipeline.Tests/             # Unit & integration tests
    ├── Unit.Tests/
    └── Integration.Tests/
```

---

## 🎯 Key Features

### 1. Configuration-Driven

**No code changes required** for new clients or field mappings.

```json
{
  "shortClientId": "503",
  "fullClientId": "2503",
  "inputRecordLength": 4000,
  "ddFiles": {
    "input": "clients/503/schemas/mb1500.dd",
    "output": "clients/503/schemas/mb2000.dd"
  }
}
```

### 2. Comprehensive Validation

Byte-level comparison with expected outputs:

```bash
./MBCNTR.Pipeline.Host run --job 69172 --client 503
# ✅ Parity check: 100.00% (0 differences)
```

### 3. Structured Logging

Every action logged with context:

```
[10:23:45 INF] [69172] Stage Container started
[10:23:47 INF] [69172] ✅ Container completed: 5 records in 2134ms
[10:23:47 INF] [69172] Stage EBCDIC started
[10:23:50 INF] [69172] ✅ EBCDIC completed: 5 records in 3421ms
```

### 4. Performance Metrics

Detailed metrics for each stage:

```json
{
  "Container": {
    "duration": "00:00:02.134",
    "recordsProcessed": 5,
    "bytesProcessed": 20480,
    "recordsPerSecond": 2.34,
    "megabytesPerSecond": 0.009
  }
}
```

### 5. Robust Error Handling

- Stage-level retry policies
- Graceful degradation
- Detailed error messages
- Optional rollback

---

## 🧪 Testing

### Test Coverage

- **Unit Tests**: 80%+ coverage
- **Integration Tests**: End-to-end pipeline validation
- **Parity Tests**: Byte-level comparison with legacy outputs

### Running Tests

```bash
# All tests
dotnet test

# Unit tests only
dotnet test --filter "FullyQualifiedName~Unit.Tests"

# Integration tests only
dotnet test --filter "FullyQualifiedName~Integration.Tests"

# Specific test
dotnet test --filter "FullyQualifiedName~PipelineIntegrationTests.Pipeline_Should_Process_Job69172"
```

### Test Data

```
MBCNTR.Pipeline.Tests/TestData/
├── 69172/
│   ├── input/69172.dat
│   └── expected/69172p.set
├── 80147/
└── schemas/
```

---

## 🔧 Configuration

### Directory Structure

```
config/
├── global/
│   ├── pipeline-stages.json
│   └── logging.json
└── clients/
    ├── 503/
    │   ├── client.json
    │   ├── schemas/
    │   │   ├── mb1500.dd
    │   │   └── mb2000.dd
    │   └── overrides/
    │       └── mb2000.overrides.json
    └── 277/
        └── ...
```

### Client Configuration

**Example**: `config/clients/503/client.json`

Key sections:
- **Identity**: Client IDs, display name
- **Record Specs**: Input/output record lengths
- **DD Files**: Data dictionary paths
- **Stages**: Per-stage settings and overrides
- **Validation**: Parity check configuration

See: [Configuration Reference](./CONFIG-REFERENCE.md)

### DD Files (Data Dictionaries)

CSV format defining field layout:

```csv
FieldName,Offset,Length,Type,DecimalPlaces
MB-SSN,59,5,Packed Number,0
MB-PRIN-BAL,69,7,Packed Number,2
MB-BORR-NAME,92,30,Text,0
```

Types: `Text`, `Number`, `Packed Number`, `Binary`, `Mixed`

### Override Files

JSON format for custom field mappings:

```json
{
  "overrides": [
    {
      "targetField": "MB-CLIENT-ID",
      "source": "Constant",
      "constantValue": "2503",
      "transformation": "ConstantText"
    }
  ]
}
```

---

## 🚢 Deployment

### Options

#### 1. Standalone Executable

```bash
dotnet publish -c Release -r linux-x64 --self-contained
# Deploy to /opt/mbcntr-pipeline/
```

#### 2. Docker Container

```bash
docker build -t mbcntr-pipeline:1.0 .
docker run -v $(pwd)/config:/app/config \
           -v $(pwd)/data:/app/data \
           mbcntr-pipeline:1.0 run --job 69172 --client 503
```

#### 3. Systemd Service

```bash
sudo systemctl enable mbcntr-pipeline
sudo systemctl start mbcntr-pipeline
```

See: [Technical Design Document - Section 8](./TECHNICAL-DESIGN-DOCUMENT.md#8-deployment-architecture)

---

## 📊 Monitoring

### Logs

Logs written to:
- **Console**: Real-time monitoring
- **File**: `/var/log/mbcntr/pipeline-{date}.log`
- **Error Log**: `/var/log/mbcntr/errors-{date}.log`

### Metrics

Each pipeline run generates:
- Per-stage execution time
- Records processed
- Bytes processed
- Throughput (records/sec, MB/sec)
- Error counts

### Health Checks

```bash
# Check if pipeline is healthy
curl http://localhost:5000/health

# Response:
{
  "status": "Healthy",
  "checks": {
    "configFiles": "OK",
    "ddFiles": "OK",
    "diskSpace": "OK"
  }
}
```

---

## 🐛 Troubleshooting

### Common Issues

#### Issue: `Client config not found`

**Cause**: Missing or incorrect client configuration

**Solution**:
```bash
# Validate configuration
./MBCNTR.Pipeline.Host validate --client 503

# Check file exists
ls -lh config/clients/503/client.json
```

#### Issue: `Parity check failed: 95.46%`

**Cause**: Output doesn't match expected

**Solution**:
```bash
# Enable debug logging
export Serilog__MinimumLevel__Default=Debug
./MBCNTR.Pipeline.Host run --job 69172 --client 503

# Compare outputs byte-by-byte
cmp -l expected/69172p.set output/69172p.set
```

#### Issue: `Stage timeout`

**Cause**: Large job exceeds default timeout

**Solution**:
```json
// In client.json, increase timeout
"stages": {
  "MB2000": {
    "timeout": "00:30:00"  // 30 minutes
  }
}
```

See: [Configuration Reference - Troubleshooting](./CONFIG-REFERENCE.md#9-troubleshooting)

---

## 🛠️ Development

### Prerequisites

- **.NET 8.0 SDK** ([download](https://dotnet.microsoft.com/download/dotnet/8.0))
- **Visual Studio 2022** or **VS Code**
- **Git**

### Setup

```bash
# Clone repository
git clone <repo-url>
cd MBCNTR.Pipeline

# Restore packages
dotnet restore

# Build
dotnet build

# Run tests
dotnet test

# Run locally
cd MBCNTR.Pipeline.Host
dotnet run -- run --job 69172 --client 503
```

### Coding Standards

- Follow [Microsoft C# Coding Conventions](https://learn.microsoft.com/en-us/dotnet/csharp/fundamentals/coding-style/coding-conventions)
- Use async/await for all I/O operations
- Add XML documentation comments to public APIs
- Write unit tests for all business logic
- Maintain 80%+ test coverage

See: [Implementation Guide](./IMPLEMENTATION-GUIDE.md)

---

## 📦 Implementation Phases

| Phase | Duration | Deliverables |
|-------|----------|--------------|
| **Phase 1: Foundation** | Week 1 | Core interfaces, orchestrator, configuration system |
| **Phase 2: Data Processing** | Week 2 | Decoders, encoders, DD parser, field mapper |
| **Phase 3: Stages** | Week 3-4 | All 5 stage implementations |
| **Phase 4: Testing** | Week 5 | 100% parity on test jobs, comprehensive tests |
| **Phase 5: Production** | Week 6 | Deployment, documentation, UAT |

**Total Timeline**: 6 weeks

See: [Technical Design Document - Section 9](./TECHNICAL-DESIGN-DOCUMENT.md#9-implementation-phases)

---

## 🎓 Learning Resources

### For New Developers

1. Read [Technical Design Document](./TECHNICAL-DESIGN-DOCUMENT.md) - Architecture overview
2. Follow [Implementation Guide](./IMPLEMENTATION-GUIDE.md) - Step-by-step coding
3. Study existing stages - Pattern examples
4. Run tests - Understand expected behavior

### For Business Analysts

1. Review [Configuration Reference](./CONFIG-REFERENCE.md) - Understand field mappings
2. Examine DD files - Data structure definitions
3. Review override files - Custom mapping logic
4. Read [Design Validation](./design-validation.md) - Requirements compliance

### For Operations

1. [Configuration Reference](./CONFIG-REFERENCE.md) - How to configure clients
2. [Technical Design Document - Section 8](./TECHNICAL-DESIGN-DOCUMENT.md#8-deployment-architecture) - Deployment options
3. Monitoring section (this README) - Health checks and logs

---

## 📞 Support

### Documentation

- **Architecture**: [Technical Design Document](./TECHNICAL-DESIGN-DOCUMENT.md)
- **Development**: [Implementation Guide](./IMPLEMENTATION-GUIDE.md)
- **Configuration**: [Configuration Reference](./CONFIG-REFERENCE.md)
- **Requirements**: [Design Validation](./design-validation.md)

### Contacts

- **Architecture Questions**: Architecture Team
- **Business Logic**: Business Analysts
- **Configuration Help**: DevOps Team
- **Bug Reports**: [GitHub Issues](https://github.com/yourorg/mbcntr-pipeline/issues)

---

## 📈 Project Status

### Current Implementation

This project is **ready for implementation**. All design documentation is complete:

✅ Architecture designed and validated (95% requirements compliance)  
✅ Component interfaces defined  
✅ Configuration system specified  
✅ Implementation guide prepared  
✅ Test strategy documented  
✅ Deployment options defined  

### Migration from Current System

**Current System**: `MBCNTR2503.Modernizer/` (POC implementation)

**Status**: Achieved 100% parity on 4 test jobs

**Migration Strategy**:
1. Keep current system for reference
2. Build new system in parallel (`MBCNTR.Pipeline/`)
3. Port reusable components (decoders, schemas)
4. Validate parity on all test jobs
5. Cutover when 100% parity achieved

See: [Technical Design Document - Section 10](./TECHNICAL-DESIGN-DOCUMENT.md#10-migration-strategy)

---

## 🏆 Success Criteria

The project will be considered successful when:

1. ✅ **100% Parity**: All test jobs produce identical output to legacy system
2. ✅ **Zero Hardcoding**: All client logic in configuration files
3. ✅ **Performance**: Process 10,000+ records/sec in MB2000 stage
4. ✅ **Test Coverage**: 80%+ unit test coverage
5. ✅ **Documentation**: Complete technical and operational docs
6. ✅ **Production Ready**: Deployed and processing real jobs

---

## 📝 Version History

| Version | Date | Changes |
|---------|------|---------|
| 1.0 | 2025-09-30 | Initial design documentation complete |

---

## 📜 License

[Your License Here]

---

## 🙏 Acknowledgments

- **Business Team**: Requirements and validation
- **Legacy Team**: COBOL logic documentation
- **Architecture Team**: System design
- **Development Team**: Implementation

---

**Ready to build the future of batch processing! 🚀**

For detailed instructions, see:
- **Developers**: [Implementation Guide](./IMPLEMENTATION-GUIDE.md)
- **Admins**: [Configuration Reference](./CONFIG-REFERENCE.md)
- **Architects**: [Technical Design Document](./TECHNICAL-DESIGN-DOCUMENT.md)
