# Complete Guide: Setting Up CC: Tweaked Autocompletion in Neovim

## Table of Contents

1. [Overview](#overview)
2. [Prerequisites](#prerequisites)
3. [What We're Installing](#what-were-installing)
4. [Step-by-Step Installation](#step-by-step-installation)
5. [Configuration Explained](#configuration-explained)
6. [Testing Your Setup](#testing-your-setup)
7. [Troubleshooting](#troubleshooting)
8. [Using Type Annotations](#using-type-annotations)
9. [Extending to Other Projects](#extending-to-other-projects)

---

## Overview

This guide will help you set up autocompletion for CC: Tweaked (ComputerCraft) in Neovim using `lua-language-server`. After following this guide, you'll have:

- ✅ Full autocompletion for all CC: Tweaked APIs (`peripheral`, `redstone`, `turtle`, `term`, etc.)
- ✅ Inline documentation when hovering over functions
- ✅ No "undefined global" warnings for CC: Tweaked globals
- ✅ Per-project configuration that doesn't affect your global Neovim settings

### What This Guide Covers

- Installing official CC: Tweaked type definitions for Lua Language Server
- Configuring your project with `.luarc.json`
- Testing and verifying the setup works
- Best practices for ComputerCraft development in Neovim

---

## Prerequisites

Before starting, ensure you have:

1. **Neovim** installed (v0.8.0 or later recommended)
2. **lua-language-server** installed (via Mason, system package manager, or manually)
3. **git** installed for cloning repositories
4. Basic familiarity with:
   - Command line/terminal
   - JSON file format
   - Neovim basics

### Verifying Prerequisites

Check if you have `lua-language-server` installed:

```bash
# If installed via Mason (common with modern Neovim configs):
ls ~/.local/share/nvim/mason/bin/lua-language-server

# If installed system-wide:
which lua-language-server
```

If you don't have it installed, you can install it through Mason in Neovim:

```vim
:Mason
" Then search for 'lua-language-server' and install it
```

---

## What We're Installing

### CC: Tweaked Type Definitions

We'll be using **[lua-ls-cc-tweaked](https://github.com/nvim-computercraft/lua-ls-cc-tweaked)** - an official library that provides:

- Type definitions for all CC: Tweaked APIs
- Documentation for functions and their parameters
- Return type information
- Support for peripheral types (monitors, modems, etc.)

### File Structure After Installation

```
~/.local/share/nvim/
└── lua-ls-libraries/
    └── cc-tweaked/
        ├── library/
        │   ├── peripheral.lua
        │   ├── redstone.lua
        │   ├── turtle.lua
        │   ├── term.lua
        │   ├── fs.lua
        │   ├── types/
        │   │   └── objects/
        │   │       └── peripheral/
        │   │           ├── Monitor.lua
        │   │           ├── Modem.lua
        │   │           └── ...
        │   └── ...
        └── config.json
```

Your project will contain:

```
your-computercraft-project/
├── .luarc.json          # LSP configuration (we'll create this)
├── your-program.lua
└── ...
```

---

## Step-by-Step Installation

### Step 1: Create the Libraries Directory

Create a directory to store the CC: Tweaked type definitions:

```bash
mkdir -p ~/.local/share/nvim/lua-ls-libraries
```

**Expected output:** No output if successful.

---

### Step 2: Clone the CC: Tweaked Definitions

Download the official type definitions:

```bash
git clone https://github.com/nvim-computercraft/lua-ls-cc-tweaked.git \
  ~/.local/share/nvim/lua-ls-libraries/cc-tweaked
```

**Expected output:**

```
Cloning into '/home/username/.local/share/nvim/lua-ls-libraries/cc-tweaked'...
remote: Enumerating objects: 114, done.
remote: Counting objects: 100% (114/114), done.
...
Receiving objects: 100% (114/114), done.
```

**Verify the installation:**

```bash
ls ~/.local/share/nvim/lua-ls-libraries/cc-tweaked/library/
```

You should see files like:

```
colors.lua  disk.lua  fs.lua  peripheral.lua  redstone.lua  turtle.lua  ...
```

---

### Step 3: Create the `.luarc.json` Configuration

Navigate to your ComputerCraft project directory:

```bash
cd /path/to/your/computercraft/project
```

Create a new file called `.luarc.json` in the root of your project:

```bash
nvim .luarc.json
```

Paste the following JSON configuration (replace `/home/username` with your actual home directory path):

```json
{
  "$schema": "https://raw.githubusercontent.com/sumneko/vscode-lua/master/setting/schema.json",
  "runtime": {
    "version": "Lua 5.2"
  },
  "workspace": {
    "library": [
      "/home/username/.local/share/nvim/lua-ls-libraries/cc-tweaked/library"
    ],
    "checkThirdParty": false
  },
  "diagnostics": {
    "globals": [
      "sleep",
      "write",
      "print",
      "printError",
      "read",
      "_HOST",
      "_CC_DEFAULT_SETTINGS",
      "colors",
      "colours",
      "commands",
      "disk",
      "fs",
      "gps",
      "help",
      "http",
      "io",
      "keys",
      "multishell",
      "os",
      "paintutils",
      "parallel",
      "peripheral",
      "pocket",
      "rednet",
      "redstone",
      "settings",
      "shell",
      "term",
      "textutils",
      "turtle",
      "vector",
      "window"
    ]
  }
}
```

**Important:** Make sure to replace `/home/username` with your actual home directory path. You can find it by running:

```bash
echo ~
```

**Save and exit** (in Neovim: `ESC`, then `:wq`, then `ENTER`)

**Verify the JSON is valid:**

```bash
python3 -m json.tool .luarc.json > /dev/null && echo "✅ Valid JSON" || echo "❌ Invalid JSON"
```

---

### Step 4: Restart Neovim

Close any open Neovim instances and reopen your project:

```bash
cd /path/to/your/computercraft/project
nvim your-program.lua
```

Wait a few seconds for the language server to initialize. You may see a message like "Loading workspace" in the bottom-right corner.

---

## Configuration Explained

Let's break down what each part of the `.luarc.json` file does:

### Schema

```json
"$schema": "https://raw.githubusercontent.com/sumneko/vscode-lua/master/setting/schema.json"
```

Provides IDE support for editing the configuration file itself (autocompletion for settings).

### Runtime Configuration

```json
"runtime": {
  "version": "Lua 5.2"
}
```

- **What it does:** Tells the language server which Lua version to use
- **Why Lua 5.2:** CC: Tweaked uses Lua 5.2 (with some Lua 5.3 features)
- **Impact:** Affects which built-in functions and syntax are recognized

### Workspace Configuration

```json
"workspace": {
  "library": [
    "/home/username/.local/share/nvim/lua-ls-libraries/cc-tweaked/library"
  ],
  "checkThirdParty": false
}
```

- **`library`:** Array of paths where the LSP looks for type definitions
  - Points to the CC: Tweaked definitions we downloaded
  - You can add multiple paths if you have other libraries
- **`checkThirdParty`:** Disables the prompt asking if you want to configure third-party libraries
  - Prevents annoying popups every time you open the project

### Diagnostics Configuration

```json
"diagnostics": {
  "globals": [
    "peripheral",
    "redstone",
    "turtle",
    ...
  ]
}
```

- **What it does:** Lists global variables that should NOT trigger "undefined global" warnings
- **Why needed:** CC: Tweaked provides these globals at runtime, but they're not in standard Lua
- **Impact:** Cleaner code without false warnings

---

## Testing Your Setup

### Test 1: Basic Autocompletion

1. Open a Lua file in your project:

   ```bash
   nvim test.lua
   ```

2. Enter insert mode (`i`) and type:

   ```lua
   peripheral.
   ```

   (including the dot)

3. **Expected result:** You should see a completion menu with options like:
   - `find`
   - `getNames`
   - `isPresent`
   - `getType`
   - `wrap`
   - `call`

### Test 2: Function Documentation

1. Type:

   ```lua
   peripheral.find
   ```

2. In normal mode, move your cursor over the word `find` and press `K`

3. **Expected result:** A hover window should appear showing:

   ```
   Find all peripherals of a given type and return them wrapped

   @param peripheralType ccTweaked.peripheral.peripheralType
   @param filter? fun(name: string, wrapped: ...): boolean
   @return ccTweaked.peripheral.wrappedPeripheral[]

   [Official Documentation](https://tweaked.cc/module/peripheral.html#v:find)
   ```

### Test 3: Other APIs

Try typing these and checking for autocompletion:

```lua
redstone.
turtle.
term.
fs.
os.
```

Each should show relevant functions for that API.

### Test 4: No False Warnings

1. Type:

   ```lua
   local monitor = peripheral.find("monitor")
   print(peripheral)
   sleep(1)
   ```

2. **Expected result:** No warnings about `peripheral` or `sleep` being undefined globals

---

## Troubleshooting

### Problem: No Autocompletion Appears

**Possible causes and solutions:**

1. **LSP not running:**
   - Check if LSP is active: `:LspInfo` in Neovim
   - You should see `lua_ls` attached to your buffer
   - If not, check your Neovim LSP configuration

2. **Wrong path in `.luarc.json`:**
   - Verify the path exists:
     ```bash
     ls -la ~/.local/share/nvim/lua-ls-libraries/cc-tweaked/library/
     ```
   - Make sure you used your actual home directory path (not the literal text `/home/username`)

3. **Invalid JSON:**
   - Validate your `.luarc.json`:
     ```bash
     python3 -m json.tool .luarc.json
     ```
   - Common mistakes:
     - Missing commas between items
     - Trailing comma after last item in array/object
     - Using single quotes instead of double quotes

4. **LSP needs restart:**
   - In Neovim, run: `:LspRestart`
   - Or close and reopen Neovim

### Problem: Autocompletion Works for `peripheral` but Not for Monitor Methods

This is expected behavior. When you write:

```lua
local monitor = peripheral.find("monitor")
monitor.  -- No specific autocompletion
```

The LSP knows `monitor` is a wrapped peripheral but doesn't know it's specifically a Monitor type.

**Solution:** Use type annotations (see next section)

### Problem: Still Getting "Undefined Global" Warnings

1. **Check your `.luarc.json` is in the right place:**
   - It should be in the root directory of your project
   - Check: `ls -la .luarc.json`

2. **Verify the globals array is complete:**
   - Compare your `.luarc.json` with the one in this guide
   - Make sure all CC: Tweaked globals are listed

3. **LSP might be using wrong config:**
   - Delete any other `.luarc.json` files in parent directories
   - Check for workspace configuration in Neovim: `:lua print(vim.inspect(vim.lsp.get_active_clients()))`

### Problem: Works in One Project but Not Another

You need a `.luarc.json` file in **each** project directory. The configuration is per-project, not global.

**Quick solution:**

```bash
cp /path/to/working/project/.luarc.json /path/to/new/project/
```

---

## Using Type Annotations

For more specific autocompletion, you can use Lua Language Server's type annotation system.

### Example: Specifying Peripheral Types

```lua
-- Without annotation: generic peripheral
local monitor = peripheral.find("monitor")
monitor.  -- Shows generic peripheral methods

-- With annotation: specific Monitor type
---@type ccTweaked.peripheral.Monitor
local monitor = peripheral.find("monitor")
monitor.  -- Shows Monitor-specific methods like setTextScale()
```

### Example: Annotating Function Parameters

```lua
---@param side string The side of the computer ("left", "right", etc.)
---@return boolean success Whether the operation succeeded
function checkPeripheral(side)
    return peripheral.isPresent(side)
end
```

### Example: Custom Type Definitions

```lua
---@class MyReactorConfig
---@field minEnergy number Minimum energy threshold
---@field maxEnergy number Maximum energy threshold
---@field controlRods number Number of control rods

---@param config MyReactorConfig
function configureReactor(config)
    -- config. now has autocompletion for your custom fields
end
```

### Available CC: Tweaked Types

Common types you can use in annotations:

- `ccTweaked.peripheral.Monitor`
- `ccTweaked.peripheral.Modem`
- `ccTweaked.peripheral.Drive`
- `ccTweaked.peripheral.Printer`
- `ccTweaked.peripheral.Speaker`
- `ccTweaked.peripheral.Computer`
- `ccTweaked.term.Redirect`
- `ccTweaked.http.Response`
- `ccTweaked.fs.ReadHandle`
- `ccTweaked.fs.WriteHandle`

To see all available types, browse:

```bash
find ~/.local/share/nvim/lua-ls-libraries/cc-tweaked/library/types -name "*.lua"
```

---

## Extending to Other Projects

### For Other Computers in the Same Minecraft World

If you have multiple ComputerCraft computers in your world:

```
world/computercraft/
├── computer/0/
├── computer/1/
│   └── programs/
│       └── your-project/
│           └── .luarc.json
└── computer/2/
    └── programs/
        └── another-project/
            └── .luarc.json  (copy here)
```

Each project needs its own `.luarc.json`:

```bash
cp computer/1/programs/your-project/.luarc.json \
   computer/2/programs/another-project/
```

### For Different Minecraft Servers/Worlds

The library path in `.luarc.json` is absolute, so it works across all projects on the same machine. Just copy the `.luarc.json` to each new project.

### Git-Tracked Projects

**Option 1: Include `.luarc.json` in Git**

- Good if everyone on your team uses Neovim/LSP
- They'll need to update the `library` path to match their system

**Option 2: Add to `.gitignore`**

```bash
echo ".luarc.json" >> .gitignore
```

- Good if team members use different editors
- Everyone sets up their own configuration

**Recommended approach:**

```bash
# Commit a template
git add .luarc.json.example

# Ignore the actual config
echo ".luarc.json" >> .gitignore
```

Then document in your README:

```markdown
## Setup for Neovim Users

Copy `.luarc.json.example` to `.luarc.json` and update the library path.
```

---

## Additional Tips

### Updating the Type Definitions

To get the latest CC: Tweaked type definitions:

```bash
cd ~/.local/share/nvim/lua-ls-libraries/cc-tweaked
git pull origin main
```

Then restart Neovim.

### Adding Custom Globals

If you use additional mods that add globals (like Advanced Peripherals), add them to the `diagnostics.globals` array:

```json
"diagnostics": {
  "globals": [
    "peripheral",
    "redstone",
    ...
    "customModGlobal"
  ]
}
```

### Performance Considerations

If you notice slowdown with large projects:

1. **Limit workspace scanning:**

   ```json
   "workspace": {
     "library": [...],
     "ignoreDir": [
       ".git",
       "node_modules",
       "temp"
     ]
   }
   ```

2. **Disable some diagnostics:**
   ```json
   "diagnostics": {
     "disable": [
       "lowercase-global",
       "trailing-space"
     ]
   }
   ```

### IDE Integration

This setup works with any editor that uses `lua-language-server`:

- **Neovim** with built-in LSP
- **VS Code** with Lua extension
- **Emacs** with lsp-mode
- **Vim** with coc.nvim or ALE

The `.luarc.json` file is editor-agnostic!

---

## Summary

You now have:

1. ✅ **Complete CC: Tweaked type definitions** installed globally
2. ✅ **Per-project configuration** via `.luarc.json`
3. ✅ **Autocompletion** for all CC: Tweaked APIs
4. ✅ **Documentation** on hover
5. ✅ **No false warnings** for CC: Tweaked globals
6. ✅ **Type annotation support** for more specific completions

### Key Files Created

```
~/.local/share/nvim/lua-ls-libraries/cc-tweaked/  (type definitions)
your-project/.luarc.json                           (LSP configuration)
```

### Next Steps

- Start coding with full autocompletion support!
- Explore type annotations for better type safety
- Check out the [CC: Tweaked documentation](https://tweaked.cc/) for API references
- Join the [ComputerCraft community](https://github.com/cc-tweaked/CC-Tweaked/discussions) for help and projects

---

## Credits

- **CC: Tweaked** by SquidDev: https://github.com/cc-tweaked/CC-Tweaked
- **lua-ls-cc-tweaked** by nvim-computercraft: https://github.com/nvim-computercraft/lua-ls-cc-tweaked
- **Lua Language Server** by sumneko: https://github.com/LuaLS/lua-language-server

---

**Enjoy coding ComputerCraft programs with full IDE support!** 🚀
