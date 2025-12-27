# Getting Started

This guide will help you build and run the demo project to understand how bidirectional gRPC plugin communication works.

## Prerequisites

### Required
- **Go 1.25+** - [Install Go](https://go.dev/dl/)
- **buf CLI** - For protobuf code generation
  ```bash
  # Install buf
  # macOS
  brew install bufbuild/buf/buf

  # Linux
  curl -sSL "https://github.com/bufbuild/buf/releases/download/v1.28.1/buf-Linux-x86_64" \
    -o /usr/local/bin/buf
  chmod +x /usr/local/bin/buf
  ```

### Optional (for Python plugin)
- **Python 3.9+** - Only needed for building the Python plugin
- **pip** - Python package manager

## Clone the Repository

```bash
git clone https://github.com/bmj2728/HostServiceTest.git
cd HostServiceTest
```

## Building the Project

### 1. Build the Host

```bash
go build -o hst .
```

This creates the `hst` executable which:
- Spawns and manages plugins
- Provides host services to plugins
- Runs the TUI or CLI demo

### 2. Build Go Plugins

```bash
# File lister plugin - demonstrates file handle operations
go build -o plugins/filelister/filelister ./plugins/filelister

# Color lister plugin - demonstrates path-based operations
go build -o plugins/colorlister/colorlister ./plugins/colorlister

# Host demo plugin - demonstration suites
go build -o plugins/hostdemo/hostdemo ./plugins/hostdemo
```

### 3. Build Python Plugin (Optional)

The Python plugin demonstrates cross-language compatibility:

```bash
cd plugins/pylelister
./build.sh
cd ../..
```

**Note:** Python is only needed for building. The resulting executable is self-contained (~21MB) and includes:
- Python 3.13 interpreter
- All dependencies (grpcio, protobuf)
- Plugin code

The built executable can run on systems without Python installed.

## Running the Demo

### Interactive TUI Mode (Recommended)

```bash
./hst
```

This launches the **Text User Interface** where you can:
- Browse all available plugins
- Select and run individual plugin functions
- Provide inputs interactively
- View scrollable output
- Run the concurrency demo

See the **[[TUI Guide]]** for detailed navigation instructions.

### CLI Demo Mode

```bash
./hst --no-tui
```

This runs all plugins concurrently and shows interleaved output demonstrating:
- Multiple plugins calling host services simultaneously
- Request/response logging with client identification
- Proper connection lifecycle management
- Automatic cleanup on shutdown

## What You'll See

### TUI Mode

When you run `./hst`, you'll see a menu-driven interface:

```
┌─────────────────────────────────────┐
│ Host Service Plugin Demo System     │
├─────────────────────────────────────┤
│ > File Lister (Go)                  │
│   Color Lister (Go)                 │
│   Python Lister                     │
│   Host Demo                         │
│   Run Concurrency Demo              │
│   Reset State                       │
│   Shutdown                          │
└─────────────────────────────────────┘
```

**Key features:**
- Navigate with arrow keys or vim-style (j/k)
- Select plugins to see their available functions
- Provide inputs for functions that need them
- Scroll through output
- Quick access to main menu, reset, and quit

### CLI Mode

In CLI mode, you'll see structured logs showing:

```
[INFO]  host: Starting plugin: filelister
[INFO]  host: Starting plugin: colorlister
[INFO]  host: Starting plugin: hostdemo
[INFO]  host: ReadDir request from client:
  client=019b05f0-a32c-7b3d-a0f1-5087d232174f
  clientOwner=filelister
  request=019b05f0-a343-7753-93aa-117a437c5321
[INFO]  host: ReadDir completed successfully:
  duration_us=120 success=true
```

This demonstrates:
- Concurrent plugin execution
- Request tracking with client/request IDs
- Microsecond-precision timing
- Proper client identification

## Project Structure

```
.
├── hst                              # Host executable (you build this)
├── main.go                          # Host implementation
├── plugins/
│   ├── filelister/
│   │   └── filelister               # Plugin executable
│   ├── colorlister/
│   │   └── colorlister              # Plugin executable
│   ├── hostdemo/
│   │   └── hostdemo                 # Plugin executable
│   └── pylelister/
│       ├── dist/pylelister          # Python plugin executable
│       ├── build.sh                 # Build script
│       └── src/                     # Python source
├── shared/
│   ├── proto/                       # Protobuf definitions
│   ├── protogen/                    # Generated Go code
│   ├── protogen_py/                 # Generated Python code
│   └── pkg/
│       ├── hostconn/                # Connection infrastructure
│       ├── hostserve/               # Host service implementations
│       ├── filelister/              # FileLister interface
│       └── hostdemo/                # HostDemo interface
└── wiki/                            # Documentation (you're here!)
```

## Verifying Your Build

### Check Built Executables

```bash
ls -lh hst plugins/*/filelister plugins/*/colorlister plugins/*/hostdemo
```

You should see:
- `hst` (~10-15MB)
- `plugins/filelister/filelister` (~8-10MB)
- `plugins/colorlister/colorlister` (~8-10MB)
- `plugins/hostdemo/hostdemo` (~8-10MB)

If you built the Python plugin:
```bash
ls -lh plugins/pylelister/dist/pylelister
```

You should see:
- `plugins/pylelister/dist/pylelister` (~21MB)

### Test Run

```bash
./hst --no-tui
```

Should output structured logs and complete without errors. Look for:
- "Starting plugin" messages for each plugin
- Request/response logs with client IDs
- "Shutting down" messages at the end
- Clean exit with no errors

## Troubleshooting

### buf command not found

Install buf CLI - see Prerequisites section above.

### Plugin executable not found

Make sure you've built all the plugins:
```bash
go build -o plugins/filelister/filelister ./plugins/filelister
go build -o plugins/colorlister/colorlister ./plugins/colorlister
go build -o plugins/hostdemo/hostdemo ./plugins/hostdemo
```

### Python build fails

The Python plugin is optional. You can skip it and run the demo with just the Go plugins.

If you want to build it:
1. Ensure Python 3.9+ is installed: `python3 --version`
2. Ensure pip is available: `pip3 --version`
3. Run the build script: `cd plugins/pylelister && ./build.sh`

### TUI doesn't display correctly

Try resizing your terminal window or running in CLI mode:
```bash
./hst --no-tui
```

## Next Steps

Now that you have the demo running:

1. **[[TUI Guide]]** - Learn how to navigate the interactive interface
2. **[[Plugin Development]]** - Create your own plugin
3. **[[API Reference]]** - Explore the 60+ host service operations
4. **[[Architecture]]** - Understand how the broker and multiplexing work

## Modifying Protobuf Definitions

If you want to add new services or modify existing ones:

```bash
# Edit .proto files in shared/proto/
# Then regenerate code
buf generate
```

This regenerates:
- Go code in `shared/protogen/`
- Python code in `shared/protogen_py/`

**Important:** Never manually edit generated files in `protogen/` or `protogen_py/`.

## Running Tests

The project includes comprehensive tests for the host services:

```bash
# Run all tests
go test ./shared/pkg/hostserve

# Run with verbose output
go test ./shared/pkg/hostserve -v

# Run with coverage
go test ./shared/pkg/hostserve -cover

# Run with race detector
go test ./shared/pkg/hostserve -race
```

See `shared/pkg/hostserve/TEST_README.md` for detailed test documentation.
