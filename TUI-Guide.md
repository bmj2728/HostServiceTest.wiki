# TUI Guide

The **Text User Interface (TUI)** provides an interactive way to explore and run plugins without writing code. It's perfect for understanding how plugins work and demonstrating capabilities.

## Launching the TUI

```bash
./hst
```

That's it! The TUI starts automatically unless you specify `--no-tui`.

## Navigation Overview

The TUI has four main views:

1. **Main Menu** - Select which plugin or demo to run
2. **Plugin Submenu** - Choose a function from the selected plugin
3. **Input View** - Provide parameters for functions that need them
4. **Output View** - See results with scrollable output

## Main Menu Navigation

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

**Keys:**
- `↑/↓` or `k/j` - Navigate menu items (vim-style supported!)
- `Enter` - Select menu item
- `Q` - Quit application

**Menu Options:**

| Option | Description |
|--------|-------------|
| **File Lister (Go)** | Standard file lister demonstrating handle-based operations |
| **Color Lister (Go)** | File lister with colored output, path-based operations |
| **Python Lister** | Cross-language Python implementation |
| **Host Demo** | Demonstration suite (GetEnv, system info, temp files) |
| **Run Concurrency Demo** | Execute all plugins simultaneously |
| **Reset State** | Clean up demo files and reset |
| **Shutdown** | Exit the application |

## Plugin Submenu

After selecting a plugin, you'll see its available functions:

```
┌─────────────────────────────────────┐
│ Host Demo Functions                 │
├─────────────────────────────────────┤
│ > GetEnv Demo                       │
│   Env Demo (System Info)            │
│   Temp Demo                         │
│                                     │
│   [B] Back  [Q] Quit                │
└─────────────────────────────────────┘
```

**Keys:**
- `↑/↓` or `k/j` - Navigate function list
- `Enter` - Select function (runs directly or goes to input view)
- `B` - Go back to main menu
- `Q` - Quit application

## Input View

For functions that require parameters, you'll see an input form:

```
┌─────────────────────────────────────┐
│ GetEnv Demo - Inputs                │
├─────────────────────────────────────┤
│ key: [HOME________________]         │
│                                     │
│     [ Execute ]  [ Cancel ]         │
│                                     │
│ [Esc] Cancel                        │
└─────────────────────────────────────┘
```

**Keys:**
- `↑/↓` - Navigate between input fields and buttons
- `Tab` - Move to next field
- `Type` - Edit the active input field
- `Backspace` - Delete last character in active field
- `Space` - Add space to active field (only works in input fields, not on buttons)
- `Enter` on input field - Move to next field
- `Enter` on Execute button - Run the plugin function
- `Enter` on Cancel button - Go back to plugin menu
- `Esc` - Cancel and go back

**Tips:**
- Leave fields empty to use sensible defaults
- Default values are shown in the field when empty
- Navigate to the Execute button and press Enter to run

## Output View

After running a function, you'll see the results:

```
┌─────────────────────────────────────┐
│ GetEnv Demo - Output                │
├─────────────────────────────────────┤
│ Environment variable: HOME          │
│ Value: /home/user                   │
│                                     │
│ Execution completed successfully    │
│                                     │
│ [Scroll: ↑/↓ PgUp/PgDn Home/End]   │
│ [B] Back [M] Menu [R] Reset [Q] Quit│
└─────────────────────────────────────┘
```

**Keys:**
- `↑/↓` or `k/j` - Scroll one line up/down
- `PgUp/PgDown` - Scroll one page up/down
- `Home` - Jump to top of output
- `End` - Jump to bottom of output
- `B` - Go back to plugin menu
- `M` - Go to main menu
- `R` - Reset demo state (cleanup files)
- `Q` - Quit application

**Scrolling:**
- Works for output longer than the view area
- Scroll position indicator shows where you are
- Large outputs are fully scrollable

## Plugin Functions Reference

### File Lister (Go) & Color Lister (Go)

**List Files**
- **Description:** Lists files in a directory
- **Inputs:**
  - `rootDir`: Root directory (default: current working directory)
  - `path`: Path relative to root (default: ".")
- **What it demonstrates:** File handle operations, ReadDir host service

### Python Lister

**List Files**
- **Description:** Lists files using Python plugin
- **Inputs:** Same as Go file listers
- **What it demonstrates:** Cross-language plugin compatibility

### Host Demo

**GetEnv Demo**
- **Description:** Retrieve an environment variable
- **Inputs:**
  - `key`: Environment variable name (default: "HOME")
- **What it demonstrates:** GetEnv host service

**Env Demo (System Info)**
- **Description:** Display comprehensive system information
- **Inputs:** None
- **What it demonstrates:**
  - User/group IDs (Getuid, Getgid, Geteuid, Getegid)
  - Process IDs (Getpid, Getppid)
  - Supplementary groups (GetGroups)
  - System directories (TempDir, UserCacheDir, UserConfigDir, UserHomeDir)

**Temp Demo**
- **Description:** Demonstrate temporary file lifecycle
- **Inputs:**
  - `pattern`: Temp file pattern (default: "Host-Demo-*-Temp")
  - `textToWrite`: Content to write (default: "This is a temp file")
- **What it demonstrates:**
  - MkdirTemp (temporary directory creation)
  - FileCreateTemp (temporary file creation)
  - FileWriter (writing to file)
  - FileStat (getting file info)
  - Automatic cleanup when plugin disconnects

## Special Features

### Concurrency Demo

Select "Run Concurrency Demo" from the main menu to execute all plugins simultaneously. This demonstrates:
- Multiple plugins calling host services at the same time
- Interleaved request patterns
- Thread-safe broker multiplexing
- Client identification in concurrent scenarios

The output shows how plugins can operate independently while sharing the same host service implementation.

### Reset State

Select "Reset State" from the main menu or press `R` in output view to:
- Clean up any files created during demos
- Remove temporary directories
- Reset the system to initial state

Useful when running multiple demos or testing different scenarios.

## Tips & Tricks

### Default Values
Most input fields have sensible defaults. You can:
- Press Enter on an empty field to use the default
- Navigate directly to Execute to run with all defaults

### Quick Navigation
- Use `M` from any output view to quickly return to main menu
- Use `Q` from anywhere to quit (you'll be prompted to confirm)

### Vim-Style Navigation
If you're a vim user:
- Use `j` to move down
- Use `k` to move up
- Works in menus and scrollable output

### Exploring Host Services
The best way to understand host services:
1. Start with "Host Demo" → "Env Demo" to see basic operations
2. Try "Temp Demo" to see file lifecycle and cleanup
3. Explore file listers to understand file handle vs path-based operations
4. Run "Concurrency Demo" to see everything working together

### Reading Output
- Look for "Request ID" and "Client ID" in verbose output
- Notice how operations are logged at receipt and completion
- Duration measurements show performance in microseconds

## Troubleshooting

### TUI doesn't display correctly
- Resize your terminal window (minimum 80x24 recommended)
- Try a different terminal emulator
- Fall back to CLI mode: `./hst --no-tui`

### Can't type in input fields
- Make sure the cursor is in the input field (indicated by active styling)
- Use Tab or arrow keys to navigate to the field
- Press Backspace to clear and start typing

### Output gets cut off
- Use scroll keys: ↑/↓, PgUp/PgDown, Home/End
- The scroll indicator shows total lines and current position

### Plugin function errors
- Check the error message in the output view
- Ensure you've provided valid inputs
- Try using default values
- Check that files/directories exist if using custom paths

## Advanced Usage

### Custom Paths
When using File Lister functions:
- `rootDir` must be an absolute path (e.g., `/home/user`)
- `path` can be relative or absolute, but must not escape rootDir
- Examples:
  - rootDir: `/home/user`, path: `.` (lists current directory)
  - rootDir: `/home/user`, path: `documents` (lists documents subdirectory)

### Environment Variables
When using GetEnv Demo:
- Try standard variables: `HOME`, `USER`, `PATH`
- Try application-specific variables
- Empty result means variable is not set

### Temporary Files
When using Temp Demo:
- Pattern can include `*` which gets replaced with random string
- Files are automatically cleaned up when plugin disconnects
- Check TempDir output to see where files are created

## Keyboard Reference Card

```
┌─────────────────────────────────────────────────┐
│ Main Menu & Plugin Menu                         │
├─────────────────────────────────────────────────┤
│ ↑/↓, k/j      Navigate                          │
│ Enter         Select                            │
│ B             Back (plugin menu only)           │
│ Q             Quit                              │
└─────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────┐
│ Input View                                      │
├─────────────────────────────────────────────────┤
│ ↑/↓           Navigate fields/buttons           │
│ Tab           Next field                        │
│ Type          Edit active field                 │
│ Backspace     Delete character                  │
│ Space         Add space                         │
│ Enter         Next field / Execute / Cancel     │
│ Esc           Cancel                            │
└─────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────┐
│ Output View                                     │
├─────────────────────────────────────────────────┤
│ ↑/↓, k/j      Scroll one line                   │
│ PgUp/PgDown   Scroll one page                   │
│ Home          Jump to top                       │
│ End           Jump to bottom                    │
│ B             Back to plugin menu               │
│ M             Main menu                         │
│ R             Reset state                       │
│ Q             Quit                              │
└─────────────────────────────────────────────────┘
```

## Next Steps

Now that you know how to use the TUI:

1. **[[Plugin Development]]** - Create your own plugin and test it in the TUI
2. **[[API Reference]]** - Explore all available host service operations
3. **[[Architecture]]** - Understand what's happening behind the scenes
