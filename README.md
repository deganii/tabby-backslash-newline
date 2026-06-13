# Tabby Backslash Newline Plugin

A Tabby terminal plugin that adds a Shift+Enter hotkey to send a newline into the terminal. By default it sends a plain newline (`\n`); an optional checkbox lets you prepend a backslash (` \\\n`) for shell line continuation. Perfect for writing multi-line shell commands, scripts, and command-line operations.

## Features

- **Plain Newline or Line Continuation**: Press Shift+Enter to send a newline. A settings checkbox toggles whether a space + backslash (` \\`) is prepended for shell line continuation.
- **Configurable Text**: Customize exactly what is sent (supports `\n`, `\t`, `\\` escapes).
- **Shell Scripting Support**: Perfect for writing long commands, complex pipes, and multi-line shell scripts
- **Multi-tab Support**: Works across all terminal tabs and split views  
- **Smart Terminal Detection**: Automatically finds the active terminal instance, including in split views
- **Cross-platform**: Uses system-appropriate line endings (Windows/Unix compatible)

## Settings

Open **Settings → Backslash Newline**:

- **Include backslash ( \\ ) for line continuation** — when checked, the hotkey sends ` \\\n` (space + backslash + newline) like classic shell line continuation. When unchecked (default), it sends only the text below.
- **Text to Send** — the text emitted by the hotkey (default `\n`, a plain newline).
- A live **Preview** shows exactly what will be sent.

> **Note:** As of v1.1.0 the default is a **plain newline** with the backslash *off*. Tick the checkbox to restore the original ` \\\n` line-continuation behavior.

## Installation

### Via Tabby Plugin Manager (Recommended)

1. Open Tabby
2. Go to **Settings** → **Plugins**
3. Search for "**Backslash Newline**"
4. Click **Install**

### Manual Installation

```bash
npm install -g tabby-backslash-newline
```

### Development Installation

1. Clone this repository
2. Install dependencies: `npm install`
3. Build the plugin: `npx tsc`
4. Copy the `dist` folder to your Tabby plugins directory

## Development

### Build Commands

```bash
# Compile TypeScript to JavaScript
npx tsc

# Watch mode for development
npx tsc --watch
```

### Project Structure

```
src/
├── index.ts          # Main plugin entry point
└── ...
dist/                 # Compiled output
package.json          # Dependencies and build config
tsconfig.json         # TypeScript configuration
```

## How It Works

The plugin sends a **space + backslash + newline** sequence (` \\\n`) when you press Shift+Enter, which is the standard shell syntax for line continuation. This allows you to:

- Break long commands across multiple lines for better readability
- Write complex shell scripts interactively
- Continue pipe chains and command sequences
- Maintain proper shell escaping and formatting

**Example usage:**
```bash
# Instead of this long one-liner:
find /path -name "*.js" -type f -exec grep -l "function" {} \; | xargs wc -l

# Write it across multiple lines with Shift+Enter:
find /path -name "*.js" -type f \\
  -exec grep -l "function" {} \; \\
  | xargs wc -l
```

### Technical Implementation

1. **HotkeyProvider**: Registers the `shift-enter-newline` hotkey with Tabby
2. **ShiftEnterHandler**: Handles the hotkey event and sends the continuation sequence
3. **Terminal Detection**: Finds the active terminal, including special handling for split views

## Use Cases

- **Long Commands**: Break complex commands with many options across multiple lines
- **Shell Scripts**: Write and test multi-line scripts interactively
- **Pipe Chains**: Create readable command pipelines
- **Configuration**: Multi-line environment variable definitions and exports

## Requirements

- Tabby Terminal v1.0.0 or higher
- Node.js and npm for building

## License

MIT License