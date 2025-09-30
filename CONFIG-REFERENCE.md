# Configuration Reference Guide

**Version:** 1.0  
**Date:** September 30, 2025  
**For:** System Administrators & DevOps  

---

## Overview

The MBCNTR Pipeline is **configuration-driven**, meaning you can add new clients, modify processing logic, and adjust system behavior **without changing code**.

All configuration is stored in JSON files under the `config/` directory.

---

## Configuration Directory Structure

```
config/
├── global/
│   ├── pipeline-stages.json      # Global stage definitions
│   └── logging.json               # Logging configuration
├── clients/
│   ├── 503/
│   │   ├── client.json           # Client 503 settings
│   │   ├── schemas/
│   │   │   ├── mb1500.dd         # Input data dictionary
│   │   │   ├── mb2000.dd         # Output data dictionary
│   │   │   └── container.dd      # Container format definition
│   │   └── overrides/
│   │       └── mb2000.overrides.json  # Field mapping overrides
│   ├── 277/
│   │   └── ...                   # Client 277 configuration
│   └── 588/
│       └── ...                   # Client 588 configuration
└── schemas/
    └── client-config.schema.json # JSON schema for validation
```

---

## 1. Global Configuration

### 1.1 Pipeline Stages Definition

**File**: `config/global/pipeline-stages.json`

Defines the available pipeline stages, their order, and default settings.

```json
{
  "$schema": "../schemas/pipeline-stages.schema.json",
  "version": "1.0",
  "stages": [
    {
      "name": "Container",
      "className": "MBCNTR.Pipeline.Stages.ContainerStage",
      "order": 1,
      "description": "Extract records from container format",
      "defaultTimeout": "00:05:00",
      "defaultRetryPolicy": {
        "maxRetries": 0,
        "delayMilliseconds": 1000,
        "exponentialBackoff": false
      }
    },
    {
      "name": "EBCDIC",
      "className": "MBCNTR.Pipeline.Stages.EbcdicConversionStage",
      "order": 2,
      "description": "Convert EBCDIC to ASCII and split records",
      "defaultTimeout": "00:10:00"
    },
    {
      "name": "KeyEnrichment",
      "className": "MBCNTR.Pipeline.Stages.KeyEnrichmentStage",
      "order": 3,
      "description": "Add transaction keys to records",
      "defaultTimeout": "00:05:00",
      "defaultRetryPolicy": {
        "maxRetries": 3,
        "delayMilliseconds": 1000,
        "exponentialBackoff": true
      }
    },
    {
      "name": "MB2000",
      "className": "MBCNTR.Pipeline.Stages.MB2000ConversionStage",
      "order": 4,
      "description": "Transform to MB2000 format",
      "defaultTimeout": "00:10:00"
    },
    {
      "name": "Validation",
      "className": "MBCNTR.Pipeline.Stages.ValidationStage",
      "order": 5,
      "description": "Validate output against expected files",
      "defaultTimeout": "00:05:00"
    }
  ]
}
```

**Field Reference**:
- `name`: Unique stage identifier (used in client config)
- `className`: Full .NET type name of the stage implementation
- `order`: Execution order (1 = first)
- `description`: Human-readable description
- `defaultTimeout`: Default timeout (format: `HH:MM:SS`)
- `defaultRetryPolicy`: Default retry settings (can be overridden per client)

---

### 1.2 Logging Configuration

**File**: `config/global/logging.json`

(Or embedded in `appsettings.json`)

```json
{
  "Serilog": {
    "MinimumLevel": {
      "Default": "Information",
      "Override": {
        "Microsoft": "Warning",
        "System": "Warning",
        "MBCNTR.Pipeline.Stages": "Debug"
      }
    },
    "WriteTo": [
      {
        "Name": "Console",
        "Args": {
          "outputTemplate": "[{Timestamp:HH:mm:ss} {Level:u3}] {Message:lj}{NewLine}{Exception}"
        }
      },
      {
        "Name": "File",
        "Args": {
          "path": "/var/log/mbcntr/pipeline-.log",
          "rollingInterval": "Day",
          "retainedFileCountLimit": 30,
          "fileSizeLimitBytes": 104857600,
          "outputTemplate": "{Timestamp:yyyy-MM-dd HH:mm:ss.fff} [{Level:u3}] [{SourceContext}] {Message:lj}{NewLine}{Exception}"
        }
      },
      {
        "Name": "File",
        "Args": {
          "path": "/var/log/mbcntr/errors-.log",
          "rollingInterval": "Day",
          "restrictedToMinimumLevel": "Error",
          "retainedFileCountLimit": 90
        }
      }
    ],
    "Enrich": ["FromLogContext", "WithMachineName", "WithThreadId"]
  }
}
```

**Log Levels**:
- `Debug`: Detailed diagnostic information
- `Information`: Normal operation messages
- `Warning`: Unexpected but recoverable issues
- `Error`: Operation failures
- `Fatal`: Critical failures requiring intervention

---

## 2. Client Configuration

### 2.1 Client Settings File

**File**: `config/clients/{clientId}/client.json`

**Example**: `config/clients/503/client.json`

```json
{
  "$schema": "../../schemas/client-config.schema.json",
  
  "shortClientId": "503",
  "fullClientId": "2503",
  "displayName": "Client 503 - Monthly Billing",
  
  "inputRecordLength": 4000,
  "outputRecordLength": 1650,
  
  "inputDirectory": "/data/input",
  "outputDirectory": "/data/output",
  
  "ddFiles": {
    "input": "config/clients/503/schemas/mb1500.dd",
    "output": "config/clients/503/schemas/mb2000.dd",
    "container": "config/clients/503/schemas/container.dd"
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
        "overridesFile": "config/clients/503/overrides/mb2000.overrides.json",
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

---

### 2.2 Field Reference

#### **Identity**

| Field | Type | Required | Description | Example |
|-------|------|----------|-------------|---------|
| `shortClientId` | string | Yes | 3-digit client ID | `"503"` |
| `fullClientId` | string | Yes | 4-digit processing client ID | `"2503"` |
| `displayName` | string | No | Human-readable name | `"Client 503 - Monthly Billing"` |

#### **Record Specifications**

| Field | Type | Required | Description | Example |
|-------|------|----------|-------------|---------|
| `inputRecordLength` | int | Yes | Input record size in bytes | `4000` |
| `outputRecordLength` | int | Yes | Output record size in bytes | `1650` |

#### **File Paths**

| Field | Type | Required | Description | Supports Placeholders |
|-------|------|----------|-------------|----------------------|
| `inputDirectory` | string | Yes | Input file directory | Yes |
| `outputDirectory` | string | Yes | Output file directory | Yes |

**Supported Placeholders**:
- `{jobId}` → Job ID (e.g., `69172`)
- `{clientId}` → Short client ID (e.g., `503`)
- `{date}` → Current date `YYYYMMDD` (e.g., `20250930`)
- `{timestamp}` → Unix timestamp (e.g., `1727702400`)

**Example**:
```json
"inputDirectory": "/data/clients/{clientId}/input",
"outputDirectory": "/data/clients/{clientId}/output/{date}"
```

#### **DD Files**

| Key | Description | Format |
|-----|-------------|--------|
| `input` | Input data dictionary (MB1500) | CSV |
| `output` | Output data dictionary (MB2000) | CSV |
| `container` | Container format definition | CSV |

**Note**: Paths can be absolute or relative to the config directory.

#### **Stages**

Per-stage configuration. Each stage can have:

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `enabled` | bool | `true` | Whether to run this stage |
| `timeout` | string | (from global) | Timeout `HH:MM:SS` |
| `retryPolicy` | object | (from global) | Retry configuration |
| `settings` | object | `{}` | Stage-specific settings |

**Retry Policy**:
```json
"retryPolicy": {
  "maxRetries": 3,
  "delayMilliseconds": 1000,
  "exponentialBackoff": false
}
```

**Stage-Specific Settings**:

**Container Stage**:
```json
"settings": {
  "outputFormats": [".4300", ".dat.rectype", ".dat.total"],
  "keepIntermediateFiles": true
}
```

**EBCDIC Stage**:
```json
"settings": {
  "charset": "IBM037",     // EBCDIC code page
  "splitRecords": true     // Split into separate files
}
```

**MB2000 Stage**:
```json
"settings": {
  "overridesFile": "config/clients/503/overrides/mb2000.overrides.json",
  "validateOutput": true
}
```

#### **Validation**

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `enabled` | bool | `true` | Enable parity validation |
| `expectedOutputPath` | string | `""` | Path to expected outputs (supports placeholders) |
| `failOnMismatch` | bool | `false` | Fail pipeline if parity < 100% |
| `byteLevelComparison` | bool | `true` | Byte-by-byte comparison |
| `filesToValidate` | array | `[]` | Files to validate (empty = all) |

#### **Auto Detection**

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `enabled` | bool | `false` | Auto-detect client from input file |
| `clientIdOffset` | int | `0` | Byte offset of client ID in input |
| `clientIdLength` | int | `4` | Length of client ID field |
| `encoding` | string | `"IBM037"` | Encoding of client ID field |

---

## 3. DD Files (Data Dictionaries)

### 3.1 Format

DD files are **CSV** with the following structure:

```csv
FieldName,Offset,Length,Type,DecimalPlaces
MB-FILLER-1,0,48,Text,0
MB-SEQ,48,4,Number,0
MB-TRAN-KEY,52,7,Number,0
MB-SSN,59,5,Packed Number,0
MB-PRIN-BAL,69,7,Packed Number,2
...
```

### 3.2 Field Types

| Type | COBOL Equivalent | Description | Example |
|------|------------------|-------------|---------|
| `Text` | `PIC X(n)` | ASCII/EBCDIC text | Name, address |
| `Number` | `PIC 9(n)` | Display numeric (ASCII/EBCDIC digits) | Account number |
| `Packed Number` | `PIC S9(n)V99 COMP-3` | Packed decimal (BCD) | Currency, balances |
| `Binary` | `PIC S9(n) COMP` | Binary integer | Record count |
| `Mixed` | (varies) | Binary data, preserve as-is | Checksums |

### 3.3 Decimal Places

For `Packed Number` and `Binary` types, `DecimalPlaces` indicates implied decimal point.

**Examples**:
- `DecimalPlaces = 0` → Integer (e.g., `12345`)
- `DecimalPlaces = 2` → 2 decimal places (e.g., `123.45`)
- `DecimalPlaces = 5` → 5 decimal places (e.g., `0.12345`)

### 3.4 Sample DD File

**File**: `config/clients/503/schemas/mb2000.dd`

```csv
FieldName,Offset,Length,Type,DecimalPlaces
MB-FILLER-1,0,48,Text,0
MB-SEQ,48,4,Number,0
MB-JOB,52,7,Text,0
MB-TRAN-KEY,59,7,Number,0
MB-SSN,66,5,Packed Number,0
MB-CO-SSN,71,5,Packed Number,0
MB-PRIN-BAL,76,7,Packed Number,2
MB-INT-RATE,83,3,Packed Number,5
MB-TOTAL-AMOUNT-DUE,86,6,Packed Number,2
MB-BORR-NAME,92,30,Text,0
MB-BORR-STREET,122,30,Text,0
MB-BORR-CITY,152,20,Text,0
MB-BORR-STATE,172,2,Text,0
MB-BORR-ZIP,174,9,Text,0
```

---

## 4. Override Files

### 4.1 Purpose

Override files define **field mapping rules** that deviate from the default 1:1 mapping.

Use cases:
- Copy from a different source field
- Apply transformations
- Use constant values
- Conditional logic (future)

### 4.2 Format

**File**: `config/clients/503/overrides/mb2000.overrides.json`

```json
{
  "$schema": "../../../schemas/overrides.schema.json",
  "version": "1.0",
  "overrides": [
    {
      "targetField": "MB-TRAN-KEY",
      "source": "MB1100-TRAN-KEY",
      "sourceOffset": 1080,
      "sourceLength": 7,
      "transformation": "Copy",
      "description": "Transaction key from input record"
    },
    {
      "targetField": "MB-LAST-YEAR-INT-PAID",
      "source": "MB1100-INT-PAID",
      "sourceOffset": 558,
      "sourceLength": 5,
      "transformation": "PackedDecimal",
      "description": "Interest paid (packed decimal)"
    },
    {
      "targetField": "MB-CLIENT-ID",
      "source": "Constant",
      "constantValue": "2503",
      "transformation": "ConstantText",
      "description": "Hardcoded client ID"
    },
    {
      "targetField": "MB-BORR-PMT-DUE",
      "source": "MB-TOTAL-AMOUNT-DUE",
      "sourceOffset": 86,
      "sourceLength": 6,
      "transformation": "CopyWithinOutput",
      "description": "Copy from another output field"
    }
  ]
}
```

### 4.3 Override Field Reference

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `targetField` | string | Yes | Output field name (from output DD) |
| `source` | string | Yes | Source field name or `"Constant"` |
| `sourceOffset` | int | Conditional | Byte offset in input (required if not constant) |
| `sourceLength` | int | Conditional | Length in bytes (required if not constant) |
| `transformation` | string | Yes | Type of transformation to apply |
| `constantValue` | string | Conditional | Value if `source = "Constant"` |
| `description` | string | No | Human-readable description |

### 4.4 Transformation Types

| Transformation | Description | Example |
|----------------|-------------|---------|
| `Copy` | Direct byte copy | Text fields |
| `PackedDecimal` | Decode/encode packed decimal | Currency amounts |
| `Binary` | Decode/encode binary integer | Record counts |
| `ConstantText` | Set to constant text value | Client ID |
| `ConstantNumber` | Set to constant number | Default values |
| `CopyWithinOutput` | Copy from another output field | Duplicate fields |
| `ConditionalCopy` | Copy if condition met (future) | Client-specific logic |

---

## 5. Adding a New Client

### Step-by-Step Guide

#### Step 1: Create Client Directory

```bash
mkdir -p config/clients/588
mkdir -p config/clients/588/schemas
mkdir -p config/clients/588/overrides
```

#### Step 2: Create Client Configuration

**File**: `config/clients/588/client.json`

```json
{
  "shortClientId": "588",
  "fullClientId": "2588",
  "displayName": "Client 588 - Weekly Billing",
  
  "inputRecordLength": 3722,
  "outputRecordLength": 1650,
  
  "inputDirectory": "/data/input",
  "outputDirectory": "/data/output",
  
  "ddFiles": {
    "input": "config/clients/588/schemas/mb1500.dd",
    "output": "config/clients/588/schemas/mb2000.dd",
    "container": "config/clients/588/schemas/container.dd"
  },
  
  "stages": {
    "Container": { "enabled": true },
    "EBCDIC": { "enabled": true },
    "KeyEnrichment": { "enabled": true },
    "MB2000": {
      "enabled": true,
      "settings": {
        "overridesFile": "config/clients/588/overrides/mb2000.overrides.json"
      }
    },
    "Validation": { "enabled": true }
  },
  
  "validation": {
    "enabled": true,
    "expectedOutputPath": "/data/expected/{jobId}/",
    "failOnMismatch": false
  }
}
```

#### Step 3: Create DD Files

Copy and modify DD files from a similar client (e.g., 503):

```bash
cp config/clients/503/schemas/mb1500.dd config/clients/588/schemas/mb1500.dd
cp config/clients/503/schemas/mb2000.dd config/clients/588/schemas/mb2000.dd
cp config/clients/503/schemas/container.dd config/clients/588/schemas/container.dd
```

Edit the DD files to match the client's data structure.

#### Step 4: Create Override File

**File**: `config/clients/588/overrides/mb2000.overrides.json`

```json
{
  "version": "1.0",
  "overrides": [
    {
      "targetField": "MB-CLIENT-ID",
      "source": "Constant",
      "constantValue": "2588",
      "transformation": "ConstantText"
    }
  ]
}
```

Add client-specific field mappings as needed.

#### Step 5: Validate Configuration

```bash
./MBCNTR.Pipeline.Host validate --client 588
```

Expected output:
```
✅ Configuration for client 588 is valid
   - Client config: OK
   - DD files: OK
   - Override file: OK
```

#### Step 6: Test with Sample Job

```bash
# Place test input file
cp test-data/sample.dat /data/input/99999.dat

# Run pipeline
./MBCNTR.Pipeline.Host run --job 99999 --client 588

# Check output
ls -lh /data/output/99999/
```

---

## 6. Configuration Validation

### Validate Before Deployment

```bash
# Validate specific client
./MBCNTR.Pipeline.Host validate --client 503

# Validate all clients
./MBCNTR.Pipeline.Host validate --all
```

### Common Validation Errors

#### Error: `Client config not found`
```
❌ Client config not found: config/clients/503/client.json
```
**Solution**: Ensure the client directory and `client.json` file exist.

#### Error: `DD file not found`
```
❌ DD file not found: config/clients/503/schemas/mb2000.dd
```
**Solution**: Check the `ddFiles` paths in `client.json`.

#### Error: `Invalid record length`
```
❌ Input record length (4000) does not match DD file total (3950)
```
**Solution**: Verify `inputRecordLength` matches the DD file's maximum offset + length.

#### Error: `Override references unknown field`
```
❌ Override target field 'MB-INVALID-FIELD' not found in output DD
```
**Solution**: Ensure all `targetField` names exist in the output DD file.

---

## 7. Performance Tuning

### Adjust Timeouts

If jobs are large and stages time out:

```json
"stages": {
  "MB2000": {
    "timeout": "00:30:00"  // Increase to 30 minutes
  }
}
```

### Disable Validation (Production)

For production runs where validation is not needed:

```json
"validation": {
  "enabled": false
}
```

### Reduce Logging

For high-volume production:

```json
"Serilog": {
  "MinimumLevel": {
    "Default": "Warning"  // Only warnings and errors
  }
}
```

---

## 8. Environment-Specific Configuration

### Development

**File**: `appsettings.Development.json`

```json
{
  "Serilog": {
    "MinimumLevel": {
      "Default": "Debug"
    }
  },
  "DefaultInputDirectory": "./test-data/input",
  "DefaultOutputDirectory": "./test-data/output",
  "Validation": {
    "FailOnMismatch": true
  }
}
```

### Production

**File**: `appsettings.Production.json`

```json
{
  "Serilog": {
    "MinimumLevel": {
      "Default": "Information"
    }
  },
  "DefaultInputDirectory": "/data/prod/input",
  "DefaultOutputDirectory": "/data/prod/output",
  "Validation": {
    "FailOnMismatch": false,
    "Enabled": false
  }
}
```

### Load Environment-Specific Config

```bash
# Development
export ASPNETCORE_ENVIRONMENT=Development
./MBCNTR.Pipeline.Host run --job 69172 --client 503

# Production
export ASPNETCORE_ENVIRONMENT=Production
./MBCNTR.Pipeline.Host run --job 69172 --client 503
```

---

## 9. Troubleshooting

### Check Configuration is Loaded

Enable debug logging to see loaded configuration:

```bash
export Serilog__MinimumLevel__Default=Debug
./MBCNTR.Pipeline.Host run --job 69172 --client 503
```

Look for log entries like:
```
[DEBUG] Loaded client config for 503: inputRecordLength=4000, outputRecordLength=1650
[DEBUG] Loaded 247 field definitions from mb2000.dd
[DEBUG] Loaded 15 overrides from mb2000.overrides.json
```

### Validate DD File Format

```bash
# Check for correct CSV format
head -5 config/clients/503/schemas/mb2000.dd

# Should output:
# FieldName,Offset,Length,Type,DecimalPlaces
# MB-FILLER-1,0,48,Text,0
# MB-SEQ,48,4,Number,0
# ...
```

### Test Override Resolution

Enable detailed logging for the MB2000 stage:

```json
"Serilog": {
  "MinimumLevel": {
    "Override": {
      "MBCNTR.Pipeline.Stages.MB2000ConversionStage": "Debug"
    }
  }
}
```

---

## 10. Best Practices

### ✅ DO

1. **Version control all configuration files**
2. **Use descriptive field descriptions in overrides**
3. **Validate configuration before deploying**
4. **Keep client-specific logic in overrides, not code**
5. **Document any non-obvious mappings**

### ❌ DON'T

1. **Don't hardcode paths in config** - use placeholders
2. **Don't duplicate common settings** - use global defaults
3. **Don't skip validation** - always test new configs
4. **Don't mix client configs** - keep them isolated
5. **Don't modify DD files without business approval**

---

## 11. Quick Reference

### Placeholder Tokens

| Token | Example | Description |
|-------|---------|-------------|
| `{jobId}` | `69172` | 5-digit job ID |
| `{fullJobId}` | `2169172` | 7-digit job ID (future) |
| `{clientId}` | `503` | Short client ID |
| `{fullClientId}` | `2503` | Full client ID |
| `{date}` | `20250930` | Current date YYYYMMDD |
| `{datetime}` | `20250930-143022` | Current datetime |
| `{timestamp}` | `1727702400` | Unix timestamp |

### Field Types

| Type | Size | Example Value | Notes |
|------|------|---------------|-------|
| Text | Variable | `"John Doe"` | ASCII/EBCDIC chars |
| Number | Variable | `12345` | Display numeric |
| Packed Number | 1-16 bytes | `123.45` | BCD format |
| Binary | 2, 4, 8 bytes | `1000` | Integer |
| Mixed | Variable | (binary) | Preserve bytes |

### Transformation Types

| Type | From | To | Use Case |
|------|------|----|----|
| Copy | Input bytes | Output bytes | Simple copy |
| PackedDecimal | Packed | Packed | Currency fields |
| Binary | Binary | Binary | Counts, IDs |
| ConstantText | N/A | ASCII text | Fixed values |
| CopyWithinOutput | Output field | Output field | Duplicates |

---

## Appendix: Full Client Config Example

**File**: `config/clients/503/client.json`

```json
{
  "$schema": "../../schemas/client-config.schema.json",
  "shortClientId": "503",
  "fullClientId": "2503",
  "displayName": "Client 503 - Monthly Billing",
  "inputRecordLength": 4000,
  "outputRecordLength": 1650,
  "inputDirectory": "/data/input",
  "outputDirectory": "/data/output",
  "ddFiles": {
    "input": "config/clients/503/schemas/mb1500.dd",
    "output": "config/clients/503/schemas/mb2000.dd",
    "container": "config/clients/503/schemas/container.dd"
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
        "overridesFile": "config/clients/503/overrides/mb2000.overrides.json",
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
    "filesToValidate": ["p.set", "p.asc", "e.asc", "e.txt"]
  },
  "autoDetection": {
    "enabled": false,
    "clientIdOffset": 0,
    "clientIdLength": 4,
    "encoding": "IBM037"
  }
}
```

---

**For support, contact the DevOps team or refer to the [Technical Design Document](./TECHNICAL-DESIGN-DOCUMENT.md).**
