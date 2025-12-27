# Decoupled Bidirectional gRPC Plugin Communication

![Go Version](https://img.shields.io/badge/Go-1.25%2B-00ADD8?logo=go&logoColor=white)
![Python Version](https://img.shields.io/badge/Python-3.9%2B-3776AB?logo=python&logoColor=white)
![gRPC](https://img.shields.io/badge/gRPC-Protocol-244c5a?logo=grpc)
![License](https://img.shields.io/badge/License-MIT-blue)

> **A demonstration project** that shows patterns for building production-ready plugin systems with HashiCorp's go-plugin. It fills gaps in existing documentation by showing how to build **decoupled, secure, and extensible** bidirectional communication between host and plugins.

## What This Project Demonstrates

```
┌─────────────────────────────────────────────────────────────────────┐
│  🚀 Production-Ready Patterns  |  🔒 Sandboxed Execution            │
│  🌐 Cross-Language Support     |  📦 Reusable Infrastructure        │
│  🎯 One Service, Many Plugins  |  ⚡ Concurrent & Thread-Safe       │
│  🖥️  Interactive TUI Interface  |  🧪 Comprehensive Test Suite       │
└─────────────────────────────────────────────────────────────────────┘
```

**At a Glance:**
- ✅ **4 example plugins** (3 Go, 1 Python) demonstrating real-world patterns
- ✅ **60+ host service operations** covering filesystem, processes, and more
- ✅ **Interactive TUI** for exploring and running plugins
- ✅ **Automatic client identification** for capability-based security
- ✅ **Cross-language compatibility** with plans for full Python SDK
- ✅ **Production patterns** that scale from demos to real plugin systems

## Why This Exists

Most go-plugin examples show simple unidirectional communication: host calls plugin. Done. But real-world plugin systems need more:

- **Plugins need to call back to the host** for controlled resource access
- **Security matters**: plugins shouldn't have direct filesystem/network access
- **Multiple plugins should share services** without code duplication
- **Adding new capabilities should be trivial**, not require refactoring

The examples in the go-plugin repo don't show these patterns clearly. This project does.

## Quick Start

### Prerequisites
- Go 1.25+
- buf CLI (for protobuf generation)

### Build and Run

```bash
# Build everything
go build -o hst .
go build -o plugins/filelister/filelister ./plugins/filelister
go build -o plugins/colorlister/colorlister ./plugins/colorlister
go build -o plugins/hostdemo/hostdemo ./plugins/hostdemo

# Optional: Build Python plugin (requires Python 3.9+ for building)
cd plugins/pylelister && ./build.sh && cd ../..

# Run with TUI (recommended)
./hst

# Or run CLI demo
./hst --no-tui
```

The **TUI (Text User Interface)** provides an interactive menu for:
- Exploring all plugin capabilities
- Running individual plugin functions
- Viewing output in a scrollable interface
- Running the concurrency demo to see plugins execute simultaneously

See the **[[TUI Guide]]** for detailed navigation instructions.

## Architecture

```
┌──────────────────────────────────────────────────────────────────────────────────┐
│                              Host Process                                         │
│                                                                                   │
│  ┌─────────────────────────────────────────────────────────────────────────┐    │
│  │           Shared Host Service Implementation                            │    │
│  │  File I/O, Links, Permissions, Process/Env, Temp Files...              │    │
│  └──────────────┬─────────────┬─────────────┬──────────────────────────┘    │
│                 │             │             │                                   │
│    ┌────────────┴───┐  ┌──────┴──────┐  ┌──┴──────────┐                       │
│    │  Broker 1      │  │  Broker 2   │  │  Broker 3   │                       │
│    │ (multiplexer)  │  │(multiplexer)│  │(multiplexer)│                       │
│    └────────┬───────┘  └──────┬──────┘  └──┬──────────┘                       │
│             │                  │            │                                   │
└─────────────┼──────────────────┼────────────┼───────────────────────────────────┘
              │                  │            │
    ┌─────────┴────────┐  ┌──────┴─────┐  ┌─┴─────────┐     ┌──────────────────┐
    │                  │  │            │  │           │     │                  │
┌───┼───────────┐  ┌───┼────────┐  ┌──┼──────┐  ┌───┼───────────────┐        │
│ Go Plugin 1   │  │ Go Plugin2 │  │ Go P3  │  │ Python Plugin     │        │
│ (filelister)  │  │(colorlist.)│  │(hostdm)│  │ (pylelister)      │        │
│               │  │            │  │        │  │                   │        │
│ Uses host     │  │ Uses host  │  │ Demo   │  │ Independent FS    │        │
│ services      │  │ services   │  │ suites │  │ access (no broker)│        │
│ securely      │  │ securely   │  │        │  │ (SDK needed)      │        │
└───────────────┘  └────────────┘  └────────┘  └───────────────────┘        │
```

**Key insights**:
- Go plugins are isolated processes using host services for secure, auditable resource access
- Python plugin demonstrates cross-language compatibility
- All plugins run as separate processes with capability-based permissions

## Documentation

### Getting Started
- **[[Getting Started]]** - Detailed setup, building, and first run
- **[[TUI Guide]]** - Interactive interface navigation and usage

### Development
- **[[Plugin Development]]** - Create your own plugins
- **[[Cross Language Plugins]]** - Python plugins and polyglot architecture
- **[[API Reference]]** - Complete host services API (60+ operations)

### Advanced
- **[[Architecture]]** - Technical deep dives, broker mechanics, security patterns

## What Makes This Different

### 1. Clean Separation of Concerns

```go
// In your host - ONE LINE to setup host services for any plugin
hostconn.EstablishHostServices(plugin, hostServices, logger)
```

The `hostconn` package handles all the broker complexity, making host service setup trivial.

### 2. One Service Implementation, Multiple Plugins

```go
// Create ONE host service implementation
hostServices := hostserve.NewHostServices(...)

// Share it with multiple plugins - one line each
hostconn.EstablishHostServices(plugin1, hostServices, logger)
hostconn.EstablishHostServices(plugin2, hostServices, logger)
```

### 3. Optional Host Services

Plugins that don't need host services? Just skip implementing the `HostConnection` interface. No boilerplate needed.

### 4. Easy Extensibility

Adding a new host service function follows a clear pattern:
1. Update proto and regenerate
2. Update the interface
3. Implement business logic
4. Add gRPC wrappers

All existing plugins can now call your new method. No plugin code changes needed.

### 5. Automatic Client Identification

The foundation for capability-based security:
- Each plugin gets a unique client ID
- All operations are logged with client identity
- Build sandboxing and audit trails on top

## Example Plugins

**Go Plugins (with host services):**
- **`hostdemo`** - Demonstration suite (GetEnvDemo, EnvDemo, TempDemo)
- **`filelister`** - File handle operations, streaming, lifecycle management
- **`colorlister`** - Path-based operations, colored output, temp file handling

**Python Plugin (cross-language):**
- **`pylelister`** - Demonstrates protocol compatibility across languages

## Contributing

This is an educational project. Improvements that clarify patterns or demonstrate additional capabilities are welcome.

Contributions toward the Python SDK (`goplugin-py`) would be particularly valuable for the community.

## License

MIT License - provided as-is for educational purposes.

---

**Questions?** This project exists to help the community understand production-ready patterns for go-plugin. Open an issue if anything is unclear.

