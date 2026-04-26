# Neovim NvChad Guide

This guide is for your current Neovim setup installed on Arch Linux.

Active config:

```bash
~/.config/nvim -> /home/somonor/dotfiles/.config/nvim
```

Main command:

```bash
nvim
```

## What Is Installed

Your setup uses:

- Neovim `0.12.2`
- NvChad starter config
- Lazy.nvim plugin manager
- Mason tool installer
- Telescope fuzzy finder
- NvimTree file explorer
- Treesitter syntax parser
- LSP support for Lua, TypeScript, HTML, CSS, JSON, Tailwind, and Bash
- Formatters: Prettier, Stylua, Shfmt
- Extra plugins: Gitsigns, Autopairs, Todo Comments

## Basic Start

Open Neovim:

```bash
nvim
```

Open a file:

```bash
nvim file.txt
```

Open current folder:

```bash
nvim .
```

Quit:

```vim
:q
```

Force quit without saving:

```vim
:q!
```

Save:

```vim
:w
```

Save and quit:

```vim
:wq
```

## Modes

Neovim has modes:

- Normal mode: navigation and commands
- Insert mode: typing text
- Visual mode: selecting text
- Command mode: running commands with `:`

Important keys:

- `i`: enter insert mode before cursor
- `a`: enter insert mode after cursor
- `Esc`: return to normal mode
- `jk`: return to normal mode from insert mode
- `v`: visual selection mode
- `:`: command mode
- `;`: also enters command mode in this setup

## Leader Key

Your leader key is:

```text
Space
```

When this guide says `<leader>`, press `Space`.

Example:

```text
<leader>ff
```

Means:

```text
Space, then f, then f
```

## Your Custom Keymaps

File and buffer:

- `Ctrl+s`: save file
- `<leader>w`: save file
- `<leader>q`: quit current window
- `<leader>x`: close current buffer
- `<leader>nh`: clear search highlight

File explorer:

- `<leader>e`: toggle file explorer

Search with Telescope:

- `<leader>ff`: find files
- `<leader>fg`: search text in project
- `<leader>fb`: list open buffers
- `<leader>fh`: search help tags

Formatting:

- `<leader>fm`: format current file

Moving lines:

- `Alt+j`: move current line down
- `Alt+k`: move current line up
- In visual mode, `J`: move selected lines down
- In visual mode, `K`: move selected lines up

Indenting visual selection:

- `<`: indent left and keep selection
- `>`: indent right and keep selection

## NvChad Default Useful Keys

NvChad includes many default keymaps.

Open the keymap helper:

```text
Space
```

Wait a moment after pressing `Space`; the helper popup will show available mappings.

Common NvChad keys:

- `<leader>ch`: open NvChad cheatsheet
- `<leader>th`: change theme
- `<leader>n`: toggle line numbers
- `<leader>rn`: toggle relative numbers
- `<tab>`: next buffer
- `<S-tab>`: previous buffer

## Plugin Manager

Lazy.nvim manages plugins.

Open plugin manager:

```vim
:Lazy
```

Useful Lazy commands:

```vim
:Lazy sync
:Lazy update
:Lazy clean
:Lazy check
```

Use:

- `sync`: install/update plugins and remove unused ones
- `update`: update plugins
- `clean`: remove unused plugin folders
- `check`: check for plugin updates

## Tool Manager

Mason manages LSP servers and formatters.

Open Mason:

```vim
:Mason
```

Installed tools include:

- `lua-language-server`
- `typescript-language-server`
- `tailwindcss-language-server`
- `bash-language-server`
- `vscode-html-language-server`
- `vscode-css-language-server`
- `vscode-json-language-server`
- `prettier`
- `stylua`
- `shfmt`

Install a tool manually:

```vim
:MasonInstall tool-name
```

Example:

```vim
:MasonInstall pyright
```

## LSP Usage

LSP gives autocomplete, diagnostics, go-to-definition, hover docs, and code actions.

Useful commands:

```vim
:LspInfo
:checkhealth vim.lsp
```

Common LSP actions usually available through NvChad mappings:

- `gd`: go to definition
- `K`: hover documentation
- `<leader>ca`: code action
- `<leader>ra`: rename symbol

If LSP does not start:

1. Open the file inside a project folder.
2. Run `:LspInfo`.
3. Run `:Mason` and confirm the server is installed.
4. Restart Neovim.

## Formatting

This setup formats on save using Conform.

Configured formatters:

- Lua: `stylua`
- JavaScript/TypeScript/HTML/CSS/JSON/YAML/Markdown: `prettier`
- Shell/Bash: `shfmt`

Manual format:

```text
<leader>fm
```

Or command:

```vim
:lua require("conform").format({ async = true, lsp_fallback = true })
```

## File Explorer

Toggle explorer:

```text
<leader>e
```

Inside the file explorer:

- `Enter`: open file/folder
- `a`: add file/folder
- `d`: delete file/folder
- `r`: rename
- `R`: refresh
- `q`: close explorer

## Searching

Find files:

```text
<leader>ff
```

Search text:

```text
<leader>fg
```

Search open buffers:

```text
<leader>fb
```

Search help:

```text
<leader>fh
```

## Buffers

A buffer is an opened file.

Useful actions:

- `<tab>`: next buffer
- `<S-tab>`: previous buffer
- `<leader>x`: close current buffer
- `<leader>fb`: list buffers

## Theme

Current theme:

```text
catppuccin
```

Change theme:

```text
<leader>th
```

Theme config file:

```bash
/home/somonor/dotfiles/.config/nvim/lua/chadrc.lua
```

## Important Config Files

Main config folder:

```bash
/home/somonor/dotfiles/.config/nvim
```

Main files:

```bash
/home/somonor/dotfiles/.config/nvim/init.lua
/home/somonor/dotfiles/.config/nvim/lua/chadrc.lua
/home/somonor/dotfiles/.config/nvim/lua/options.lua
/home/somonor/dotfiles/.config/nvim/lua/mappings.lua
/home/somonor/dotfiles/.config/nvim/lua/plugins/init.lua
/home/somonor/dotfiles/.config/nvim/lua/configs/lspconfig.lua
/home/somonor/dotfiles/.config/nvim/lua/configs/conform.lua
```

What each file does:

- `init.lua`: bootstraps Lazy.nvim and NvChad
- `chadrc.lua`: NvChad theme and UI settings
- `options.lua`: editor options
- `mappings.lua`: custom keyboard shortcuts
- `plugins/init.lua`: extra plugins
- `configs/lspconfig.lua`: LSP setup
- `configs/conform.lua`: formatting setup

## Add A New Plugin

Edit:

```bash
/home/somonor/dotfiles/.config/nvim/lua/plugins/init.lua
```

Example plugin block:

```lua
{
  "folke/which-key.nvim",
  opts = {},
}
```

Then open Neovim and run:

```vim
:Lazy sync
```

## Add A New Language Server

Example: Python.

Install Pyright:

```vim
:MasonInstall pyright
```

Edit:

```bash
/home/somonor/dotfiles/.config/nvim/lua/configs/lspconfig.lua
```

Add `pyright` to the `servers` list:

```lua
local servers = {
  "bashls",
  "cssls",
  "html",
  "jsonls",
  "lua_ls",
  "pyright",
  "tailwindcss",
  "ts_ls",
}
```

Restart Neovim.

## Add A Formatter

Example: Python formatter.

Install formatter:

```vim
:MasonInstall black
```

Edit:

```bash
/home/somonor/dotfiles/.config/nvim/lua/configs/conform.lua
```

Add:

```lua
python = { "black" },
```

Restart Neovim.

## Update Everything

Update Arch packages:

```bash
sudo pacman -Syu
```

Update plugins:

```vim
:Lazy update
```

Update Mason tools:

```vim
:Mason
```

Then press `U` inside Mason if updates are available.

## Check Health

Run:

```vim
:checkhealth
```

Specific checks:

```vim
:checkhealth vim.lsp
:checkhealth nvim-treesitter
:checkhealth lazy
```

## Troubleshooting

If Neovim starts with errors:

```bash
nvim --headless +qa
```

If plugins are broken:

```vim
:Lazy sync
```

If LSP does not work:

```vim
:Mason
:LspInfo
```

If formatting does not work:

```vim
:Mason
:ConformInfo
```

If Treesitter highlight is broken:

```vim
:checkhealth nvim-treesitter
```

## Dotfiles Git Status

Your Neovim config is inside your dotfiles repo:

```bash
/home/somonor/dotfiles
```

Check changes:

```bash
git -C ~/dotfiles status
```

Commit when ready:

```bash
git -C ~/dotfiles add .config/nvim
git -C ~/dotfiles commit -m "Replace Neovim config with NvChad"
```

## Quick Daily Workflow

Open a project:

```bash
cd ~/your-project
nvim .
```

Inside Neovim:

- `<leader>e`: open file tree
- `<leader>ff`: find file
- `<leader>fg`: search text
- `i`: edit text
- `jk`: exit insert mode
- `Ctrl+s`: save
- `<leader>fm`: format
- `<leader>x`: close buffer
- `:q`: quit

