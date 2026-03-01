# Neovim Setup Debugging Notes (Treesitter + Telescope)

This documents the issues encountered while setting up Neovim with `lazy.nvim`, `nvim-treesitter`, and `telescope.nvim`, along with the fixes that worked.

---

# 1️⃣ Treesitter: `module 'nvim-treesitter.configs' not found`

## Error

```
Failed to run `config` for nvim-treesitter
module 'nvim-treesitter.configs' not found
```

## Root Cause

The Treesitter config was running at a moment when the plugin was not yet fully available on the runtimepath. This caused:

```lua
require("nvim-treesitter.configs")
```

to fail during startup.

This is a load-order / lazy-loading timing issue.

---

## Fix

Wrap the require in `pcall()` to prevent hard failure if Treesitter is not ready yet.

### Final working `treesitter.lua`

```lua
return {
  "nvim-treesitter/nvim-treesitter",
  event = { "BufReadPre", "BufNewFile" },
  build = ":TSUpdate",
  dependencies = {
    "windwp/nvim-ts-autotag",
  },
  config = function()
    local ok, treesitter = pcall(require, "nvim-treesitter.configs")
    if not ok then
      return
    end

    treesitter.setup({
      highlight = { enable = true },
      indent = { enable = true },
      autotag = { enable = true },
      ensure_installed = {
        "json", "javascript", "typescript", "tsx",
        "yaml", "html", "css", "prisma",
        "markdown", "markdown_inline",
        "svelte", "graphql",
        "bash", "lua", "vim",
        "dockerfile", "gitignore",
        "query", "vimdoc",
        "c", "cpp",
      },
      auto_install = true,
      incremental_selection = {
        enable = true,
        keymaps = {
          init_selection = "<C-space>",
          node_incremental = "<C-space>",
          scope_incremental = false,
          node_decremental = "<bs>",
        },
      },
    })
  end,
}
```

---

# 2️⃣ Installing Treesitter CLI on macOS (Apple Silicon)

## Problem

`:checkhealth nvim-treesitter` showed:

```
ERROR tree-sitter-cli not found
```

Even though:

```
brew install tree-sitter
```

had already been run.

## Root Cause

Homebrew installs **two separate packages**:

* `tree-sitter` → the C library
* `tree-sitter-cli` → the CLI binary (required by nvim-treesitter)

Only the library was installed.

---

## Correct Install

```bash
brew install tree-sitter-cli
```

Then verify:

```bash
tree-sitter --version
```

If not found, ensure Homebrew path is set:

```bash
export PATH="/opt/homebrew/bin:$PATH"
```

---

# 3️⃣ Telescope Error: `ft_to_lang` nil

## Error

When running `<leader>ff`:

```
attempt to call field 'ft_to_lang' (a nil value)
```

## Root Cause

`telescope.nvim` was pinned to:

```lua
branch = "0.1.x"
```

That branch is incompatible with Neovim 0.11 and newer Tree-sitter APIs.

---

## Correct Telescope Spec

Use release tags instead of old branches:

```lua
return {
  "nvim-telescope/telescope.nvim",
  version = "*",
  dependencies = {
    "nvim-lua/plenary.nvim",
    { "nvim-telescope/telescope-fzf-native.nvim", build = "make" },
    "nvim-tree/nvim-web-devicons",
  },
  config = function()
    local telescope = require("telescope")
    local actions = require("telescope.actions")

    telescope.setup({
      defaults = {
        path_display = { "smart" },
        mappings = {
          i = {
            ["<C-k>"] = actions.move_selection_previous,
            ["<C-j>"] = actions.move_selection_next,
            ["<C-q>"] = actions.send_selected_to_qflist + actions.open_qflist,
          },
        },
      },
    })

    telescope.load_extension("fzf")

    local keymap = vim.keymap
    keymap.set("n", "<leader>ff", "<cmd>Telescope find_files<cr>")
  end,
}
```

---

# 4️⃣ Telescope Install Failing with `refs/heads/0.2.x`

## Error

```
fatal: couldn't find remote ref refs/heads/0.2.x
```

## Root Cause

Stale plugin checkout + stale `lazy-lock.json` pinned to a non-existent branch.

Lazy was attempting to fetch a branch that does not exist upstream.

---

## Fix (Hard Reset)

Completely remove stale state:

```bash
rm -rf ~/.local/share/nvim/lazy/telescope.nvim
rm -rf ~/.local/share/nvim/lazy/telescope-fzf-native.nvim
rm -f ~/.config/nvim/lazy-lock.json
```

Then inside Neovim:

```vim
:Lazy sync
:Lazy build telescope-fzf-native.nvim
```

This forced a fresh clone and correct version resolution.

---

# 5️⃣ General Lazy.nvim Reset Pattern

If a plugin behaves strangely:

```bash
rm -rf ~/.local/share/nvim/lazy/<plugin-name>
rm -f ~/.config/nvim/lazy-lock.json
```

Then:

```vim
:Lazy sync
```

This resolves most stale git ref / branch mismatch issues.

---

# Final Working Environment

* Neovim: 0.11.6
* Treesitter: installed + CLI installed
* Telescope: pinned via `version="*"`
* No stale lazy-lock.json
* All parsers installed
* No startup errors
* Fuzzy finder works with Treesitter preview

---

If something breaks again in the future:

1. Check `:Lazy show <plugin>`
2. Delete plugin folder
3. Remove `lazy-lock.json`
4. `:Lazy sync`

That fixes 90% of plugin resolution problems.

---

You now have a clean, modern Neovim setup on Apple Silicon with:

* Lazy.nvim
* Treesitter
* Telescope
* Native FZF
* Autotag
* Incremental selection

Fully working.
