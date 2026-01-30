# IDE Settings & Keybinds

A repository for storing custom IDE configuration files, keybindings, and other settings.

## Contents

### `vim-keybinds.jsonc`

Custom Vim keybindings configuration for VS Code that enhance productivity and provide a more Vim-like editing experience.

#### Key Features

**Insert Mode**

- `jj` - Exit insert mode (alternative to Escape)

**Normal Mode**

- `K` - Insert a line break
- `<space>gd` - Go to Definition
- `<space>gr` - Find all References
- `<space>gi` - Go to Implementation
- `<space>gt` - Go to Type Definition
- `<space>sf` - Find in Files (global search)
- `<space>tt` - Toggle Terminal
- `<space>e` - Open File Explorer
- `Ctrl+j` - Move line down
- `Ctrl+k` - Move line up

**Leader Key**: Space

## Usage

To use these keybindings in VS Code:

1. Open VS Code settings (File → Preferences → Settings or `Ctrl+,`)
2. Search for "keybindings" or open the keybindings JSON file
3. Copy the contents of `vim-keybinds.jsonc` into your VS Code settings
4. Ensure the Vim extension is installed and enabled

## Requirements

- Visual Studio Code
- Vim extension (VSCodeVim)

## Notes

- The `vim.leader` is set to Space, making it convenient for custom command prefixes
- Non-recursive keybindings are used to prevent infinite loops
- The `vim.handleKeys` configuration allows Vim to handle certain keyboard shortcuts
