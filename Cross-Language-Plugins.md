# Cross-Language Plugins

One of the powerful features of go-plugin is support for plugins in different programming languages. This project includes a working Python plugin that demonstrates cross-language compatibility.

## Why Polyglot Plugins Matter

**For Plugin Authors:**
- Choose the best language for the task (Python for ML/data, Go for performance)
- Leverage existing libraries and ecosystems
- Lower barrier to entry for contributing plugins

**For System Architects:**
- Broader plugin ecosystem
- Language-agnostic security boundaries
- Consistent plugin management regardless of implementation language

## Current State: Python Plugin

The `pylelister` plugin demonstrates that the go-plugin architecture works across programming languages.

### What Works Today

✅ **Protocol compatibility** - The stdio handshake and gRPC connection protocol work seamlessly with Python

✅ **Self-contained deployment** - PyInstaller bundles Python interpreter and dependencies into single executable

✅ **Zero host dependencies** - No Python installation required on the system running the host

✅ **Polyglot architecture** - Go and Python plugins coexist in the same plugin system

✅ **Same protobuf definitions** - Protocol definitions work across both languages

### Current Limitations

⚠️ **The Python plugin does NOT use host services.** Instead, it accesses the filesystem directly.

This is because:
- Host services require bidirectional gRPC communication (plugin calling back to host)
- The go-plugin broker protocol (`GRPCBroker.StartStream`) for bidirectional communication needs to be implemented in Python
- This requires building a comprehensive Python SDK for go-plugin

For plugins that don't need host callbacks (formatters, analyzers, simple data transforms), this simplified approach works perfectly.

## Building the Python Plugin

### Prerequisites

- Python 3.9+
- pip

Note: These are only needed for **building**, not for running the final executable.

### Build Steps

```bash
cd plugins/pylelister
./build.sh
cd ../..
```

This creates `plugins/pylelister/dist/pylelister` - a self-contained executable (~21MB) that includes:
- Python 3.13 interpreter (embedded)
- Plugin code
- Generated protobuf stubs
- All dependencies (grpcio, protobuf)

### What the Build Script Does

```bash
#!/bin/bash
# Creates virtual environment
python3 -m venv build_env
source build_env/bin/activate

# Installs dependencies
pip install -r requirements.txt

# Uses PyInstaller to bundle everything
pyinstaller pylelister.spec

# Result: dist/pylelister executable
```

## Python Plugin Implementation

### Directory Structure

```
plugins/pylelister/
├── src/
│   ├── __init__.py           # Package marker
│   ├── main.py               # Entry point, stdio protocol
│   └── plugin.py             # FileLister implementation
├── dist/
│   └── pylelister            # Built executable
├── requirements.txt          # Python dependencies
├── pylelister.spec           # PyInstaller configuration
├── build.sh                  # Build script
└── README.md                 # Python plugin documentation
```

### Key Components

**1. Handshake (main.py)**

```python
def validate_handshake():
    expected_key = "TEST_KEY"
    expected_value = "TEST_VALUE"

    magic_cookie_key = os.getenv("PLUGIN_MAGIC_COOKIE_KEY")
    magic_cookie_value = os.getenv("PLUGIN_MAGIC_COOKIE_VALUE")

    if magic_cookie_key != expected_key or magic_cookie_value != expected_value:
        sys.exit(1)
```

**2. stdio Protocol (main.py)**

```python
def main():
    validate_handshake()

    # Start gRPC server
    server = grpc.server(futures.ThreadPoolExecutor(max_workers=10))
    filelister_v1_pb2_grpc.add_FileListerServicer_to_server(
        FileListerPlugin(), server
    )

    # Listen on Unix socket
    socket_path = tempfile.mktemp(suffix=".sock")
    server.add_insecure_port(f"unix://{socket_path}")
    server.start()

    # Tell host where to connect (go-plugin protocol)
    print(f"1|1|unix|{socket_path}|grpc|", flush=True)

    # Wait for shutdown signal
    server.wait_for_termination()
```

**3. Plugin Implementation (plugin.py)**

```python
class FileListerPlugin(filelister_v1_pb2_grpc.FileListerServicer):
    def List(self, request, context):
        """List files in a directory - independent implementation"""
        try:
            # Direct filesystem access (no host services)
            full_path = os.path.join(request.root_dir, request.path)
            entries = os.listdir(full_path)

            # Format as protobuf response
            result_entries = []
            for entry in sorted(entries):
                entry_path = os.path.join(full_path, entry)
                is_dir = os.path.isdir(entry_path)

                result_entries.append(
                    filelister_v1_pb2.FileEntry(
                        name=f"[Python Plugin] {entry}",
                        is_dir=is_dir
                    )
                )

            return filelister_v1_pb2.ListResponse(entries=result_entries)
        except Exception as e:
            context.set_code(grpc.StatusCode.INTERNAL)
            context.set_details(str(e))
            return filelister_v1_pb2.ListResponse()
```

### Dependencies (requirements.txt)

```
grpcio>=1.60.0
grpcio-tools>=1.60.0
protobuf>=4.25.0
pyinstaller>=6.0.0
```

## Using Python Plugins from the Host

From the host's perspective, Python plugins are identical to Go plugins:

```go
// Same code for any language
client := plugin.NewClient(&plugin.ClientConfig{
    HandshakeConfig: handshakeConfig,
    Plugins:         pluginMap,
    Cmd:             exec.Command("./plugins/pylelister/dist/pylelister"),
    AllowedProtocols: []plugin.Protocol{plugin.ProtocolGRPC},
})

rpcClient, _ := client.Client()
raw, _ := rpcClient.Dispense("fl-plugin")

// Use like any other plugin
fileLister := raw.(filelisterv1.FileListerClient)
resp, _ := fileLister.List(ctx, &filelisterv1.ListRequest{
    RootDir: "/home/user",
    Path:    ".",
})
```

The host doesn't know (or care) that it's a Python plugin.

## Comparison: Go vs Python Plugins

| Aspect | Go Plugin | Python Plugin |
|--------|-----------|---------------|
| Language | Go | Python |
| Build tool | `go build` | PyInstaller |
| Binary size | ~5-8MB | ~21MB |
| Startup time | Fast | Slightly slower |
| Runtime | Native | Embedded interpreter |
| Host integration | Identical | Identical |
| Host services | ✅ Yes | ❌ No (requires SDK) |
| Direct FS access | ❌ Via host | ✅ Direct |

## Future: Python SDK for Host Services

To enable full host service access from Python plugins, we'd need to build `goplugin-py` - a Python SDK that provides:

### Planned Features

**1. Broker Client Implementation**
- Handle the `GRPCBroker.StartStream` protocol
- Manage connection multiplexing
- Track dialable services

**2. Connection Management**
- Setup and teardown of host service connections
- Thread-safe access to host services

**3. Helper Functions**
- Simplify plugin authoring (mirroring Go's `plugin.Serve`)
- Abstract away protocol complexity

**4. Graceful Shutdown**
- Handle cleanup signals properly
- Close connections cleanly

### Future API (Conceptual)

```python
import goplugin
from host_service_pb2_grpc import HostServiceStub

class MyPlugin(FileListerServicer):
    def __init__(self, broker):
        self.broker = broker  # Handles StartStream protocol
        self.host_service = None

    def EstablishHostServices(self, request, context):
        # Dial host service via broker
        conn = self.broker.Dial(request.host_service)
        self.host_service = HostServiceStub(conn)

        # Return client ID
        return EstablishHostServicesResponse(
            client_id=self.broker.client_id()
        )

    def List(self, request, context):
        # Now can use host services securely!
        entries = self.host_service.ReadDir(
            ReadDirRequest(
                root_dir=request.root_dir,
                path=request.path
            )
        )

        # Format and return
        return ListResponse(entries=entries)

# Simple startup
goplugin.serve({
    'filelister': MyPlugin
})
```

This would unlock the full security and architectural benefits of the decoupled host service pattern for Python plugins:
- Sandboxed execution without direct filesystem access
- Capability-based security
- Full audit trails
- Consistent security boundaries across all plugin languages

## Creating Your Own Python Plugin

### Step 1: Define Protobuf Service

```protobuf
// shared/proto/myplugin/v1/myplugin.proto
syntax = "proto3";

package myplugin.v1;

service MyPlugin {
  rpc DoSomething(Request) returns (Response);
}

message Request {
  string input = 1;
}

message Response {
  string output = 1;
}
```

### Step 2: Generate Python Stubs

```bash
buf generate
```

This creates Python code in `shared/protogen_py/`.

### Step 3: Implement Plugin

```python
# plugins/myplugin/src/plugin.py
import myplugin_v1_pb2
import myplugin_v1_pb2_grpc

class MyPlugin(myplugin_v1_pb2_grpc.MyPluginServicer):
    def DoSomething(self, request, context):
        # Your logic here
        output = f"Processed: {request.input}"

        return myplugin_v1_pb2.Response(output=output)
```

### Step 4: Create Main Entry Point

```python
# plugins/myplugin/src/main.py
import grpc
import sys
import os
import tempfile
from concurrent import futures

from plugin import MyPlugin
import myplugin_v1_pb2_grpc

def validate_handshake():
    expected_key = "TEST_KEY"
    expected_value = "TEST_VALUE"

    if (os.getenv("PLUGIN_MAGIC_COOKIE_KEY") != expected_key or
        os.getenv("PLUGIN_MAGIC_COOKIE_VALUE") != expected_value):
        sys.exit(1)

def main():
    validate_handshake()

    server = grpc.server(futures.ThreadPoolExecutor(max_workers=10))
    myplugin_v1_pb2_grpc.add_MyPluginServicer_to_server(
        MyPlugin(), server
    )

    socket_path = tempfile.mktemp(suffix=".sock")
    server.add_insecure_port(f"unix://{socket_path}")
    server.start()

    print(f"1|1|unix|{socket_path}|grpc|", flush=True)
    server.wait_for_termination()

if __name__ == "__main__":
    main()
```

### Step 5: Create Build Script

```bash
# plugins/myplugin/build.sh
#!/bin/bash
set -e

echo "Building Python plugin..."

# Create virtual environment
python3 -m venv build_env
source build_env/bin/activate

# Install dependencies
pip install -r requirements.txt

# Build executable
pyinstaller myplugin.spec

echo "Build complete: dist/myplugin"
```

### Step 6: Create PyInstaller Spec

```python
# plugins/myplugin/myplugin.spec
a = Analysis(
    ['src/main.py'],
    pathex=['../../shared/protogen_py'],
    binaries=[],
    datas=[],
    hiddenimports=[
        'myplugin.v1.myplugin_pb2',
        'myplugin.v1.myplugin_pb2_grpc',
    ],
    hookspath=[],
    hooksconfig={},
    runtime_hooks=[],
    excludes=[],
    noarchive=False,
)

pyz = PYZ(a.pure)

exe = EXE(
    pyz,
    a.scripts,
    a.binaries,
    a.datas,
    [],
    name='myplugin',
    debug=False,
    bootloader_ignore_signals=False,
    strip=False,
    upx=True,
    upx_exclude=[],
    runtime_tmpdir=None,
    console=True,
    disable_windowed_traceback=False,
    argv_emulation=False,
    target_arch=None,
    codesign_identity=None,
    entitlements_file=None,
)
```

### Step 7: Build and Test

```bash
cd plugins/myplugin
./build.sh
cd ../..

# Add to host and test
./hst
```

## Production Considerations

### Self-Contained Benefits

✅ No "Python version hell" - plugin controls its Python version

✅ No dependency conflicts with other plugins

✅ Easier distribution - single file

✅ Works on systems without Python

### Current Limitations

❌ No host service callbacks (direct access instead)

❌ Larger binary size (~21MB vs ~5-8MB for Go)

❌ Slightly slower startup (embedded interpreter initialization)

### Security Note

Since Python plugins currently access resources directly rather than through host services, they're not sandboxed like Go plugins. A full implementation with the Python SDK would restore the security model.

## Why This Still Matters

Even though Python plugins don't currently use host services, this demonstration shows:

1. **Protocol compatibility** - go-plugin's stdio handshake and gRPC connection work with Python
2. **Polyglot architecture** - Multiple languages can coexist in the same system
3. **Optional complexity** - Not all plugins need bidirectional communication
4. **Foundation for future work** - This is a stepping stone toward full Python SDK

For plugins that don't need host callbacks (formatters, analyzers, simple transforms), this approach works perfectly.

## Contributing to goplugin-py

We welcome contributions toward building a full Python SDK! Key areas needed:

1. **Broker protocol implementation** - Handle `GRPCBroker.StartStream`
2. **Connection multiplexing** - Track and manage multiple services
3. **Helper utilities** - Make plugin authoring easy
4. **Testing infrastructure** - Ensure compatibility with go-plugin hosts
5. **Documentation and examples** - Help others use the SDK

This would be a valuable contribution to the go-plugin ecosystem and unlock full functionality for Python plugin authors.

## Next Steps

- **[[Plugin Development]]** - Create Go plugins with full host services
- **[[API Reference]]** - Explore host services (future Python SDK will support these)
- **[[Architecture]]** - Understand the broker and protocol mechanics
