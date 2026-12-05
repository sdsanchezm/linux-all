# neovim and lazy vim in linux

# Install

- install
    - `sudo dnf install neovim`

- path for config: `~/.config/nvim/init.vim` (**vim and nvim**)

## Lazyvim

- [docs](https://github.com/neovim/neovim/blob/master/INSTALL.md)

- Extract
    - `sudo tar -C /opt -xzf nvim-linux64.tar.gz`

- add to path
    - `export PATH="$PATH:/opt/nvim-linux64/bin"`

- validate version
    - `nvim -v`

- Install Fonts:
    - `cp *.*tf ~/.local/share/fonts`
    - `ls ~/.local/share/fonts`
    - `fc-cache -vf`

## default sudo editor

- Reload
    - `sudo update-alternatives --config editor`
- export the variable
    - `export SUDO_EDITOR=/usr/bin/vim`
- use the sudo editor
    - `sudoedit /etc/samba/smb.conf`

## documentation
  - [here](http://www.lazyvim.org/installation)
  - `mkdir ~/.config/nvim`
  - `git clone https://github.com/LazyVim/starter ~/.config/nvim`
  - `rm -rf ~/.config/.git`
  - `nvim`
  - [here 2](https://builtin.com/software-engineering-perspectives/neovim-configuration)


## edit multiple lines at once using Visual Block mode, Visual Line mode, or search and replace.

## 1. Add text to multiple lines (most useful)


To add `# ` at the beginning of all lines:

1. Move the cursor to the first line.
2. Press `Ctrl + v` to enter Visual Block mode.
3. Press `j` to select the lines below.
4. Press `I` (uppercase).
5. Type `# `.
6. Press `Esc`.

Vim applies the insertion to all selected lines.

## 2. Append text to multiple lines

To add text at the end of several lines:

1. Press `Ctrl + v`.
2. Select lines with `j` or `k`.
3. Press `$` to select through the line endings.
4. Press `A` (uppercase).
5. Type your text.
6. Press `Esc`.

## 3. Replace or delete multiple lines

- `V` — select whole lines.
- `j` / `k` — extend the selection.
- `d` — delete selected lines.
- `c` — replace selected lines with new text.
- `y` — copy selected lines.

## 4. Edit a specific range of lines with a command

Use `:` followed by a line range.

| Command | Action |
| --- | --- |
| `:5,10d` | Delete lines 5–10 |
| `:5,10s/foo/bar/g` | Replace `foo` with `bar` on lines 5–10 |
| `:5,10s/^/# /` | Comment out lines 5–10 |
| `:5,10s/$/ \\/` | Append a space and backslash to lines 5–10 |

## 5. Edit every matching line

For example, make every `FG_MAGENTA` assignment bold:

vim

```
:%s/FG_MAGENTA='\[\033\[35m\]'/FG_MAGENTA='\[\033[1;35m\]'/g
```

Alternatively, use a simpler substitution if you're replacing the ANSI color code elsewhere:

vim

```
:%s/35m/1;35m/g
```

Tip: In Vim and Neovim, `Esc` exits Visual mode, and `u` undoes your last change.

## keymapping

A keymap binds a key (or a short sequence) to a command. In Neovim you set them in Lua. LazyVim already ships a large set; your own mappings go in `~/.config/nvim/lua/config/keymaps.lua`, which loads on startup.

### Use the mappings you already have

LazyVim uses **Space** as the leader key. Most plugin actions start with Space, then one or two more keys.

- Press `Space` and wait. Which-key opens a menu of what that prefix does. Keep typing the next key, or press the key shown next to the action you want.
- Search every mapping: `Space` then `s` then `k` (`<leader>sk`). Type part of the description or the keys.
- From the command line:
    - `:map` — every mapping
    - `:nmap` — Normal mode only (`:imap` Insert, `:vmap` Visual, `:xmap` Visual block/char)
    - `:map <leader>w` — one specific mapping. `<leader>` is your leader key.
    - `:verbose map <leader>w` — same mapping, plus the file that defined it.

Modes decide when a mapping is active:

| Mode | You are in it when | Typical use |
| --- | --- | --- |
| `n` | Normal (default after `Esc`) | Motions, leader commands, saving |
| `i` | Insert (`i`, `a`, `o`) | Completion, escaping insert |
| `v` or `x` | Visual (`v`, `V`, `Ctrl-v`) | Act on a selection |
| `t` | Terminal (`:terminal`) | Leave the terminal window |
| `c` | Command-line (`:`) | Command-line shortcuts |

Special key names inside a mapping string:

| Written as | Means |
| --- | --- |
| `<leader>` | Leader (Space in LazyVim) |
| `<localleader>` | Buffer-local leader (LazyVim default is `\`) |
| `<CR>` | Enter |
| `<Esc>` | Escape |
| `<C-s>` | Ctrl+s |
| `<A-j>` or `<M-j>` | Alt+j |
| `<S-Tab>` | Shift+Tab |

### Add or change a mapping

1. Open the config file:

```
nvim ~/.config/nvim/lua/config/keymaps.lua
```

2. Add a mapping and restart Neovim, or run `:source %` while that file is open.

```lua
-- mode, keys, action, options
vim.keymap.set("n", "<leader>w", "<cmd>w<cr>", { desc = "Save file" })
```

- First argument is the mode. A table sets several modes at once: `{ "n", "v" }`.
- Second argument is the keys you press.
- Third argument is the action: a Vim command string, or a Lua function.
- `desc` is the label Which-key and `<leader>sk` show. Set it on every mapping.
- `silent = true` hides the command echo. `vim.keymap.set` already uses `noremap` (your mapping will not recurse into another mapping).

More examples:

```lua
local map = vim.keymap.set

-- run a Vim command
map("n", "<leader>q", "<cmd>q<cr>", { desc = "Quit window" })

-- run Lua
map("n", "<leader>h", function()
  vim.lsp.buf.hover()
end, { desc = "Hover docs" })

-- Insert mode: jk leaves insert
map("i", "jk", "<Esc>", { desc = "Leave insert mode" })

-- Visual mode: move the selection down
map("v", "J", ":m '>+1<CR>gv=gv", { desc = "Move selection down", silent = true })

-- only the current buffer (pass the buffer number, 0 = current)
map("n", "<leader>x", "<cmd>bd<cr>", { desc = "Close buffer", buffer = true })
```

Reload after editing:

- `:source %` from `keymaps.lua`, or
- quit and open `nvim` again.

Leader must be set **before** plugins load. LazyVim already sets it to Space in its options. To change it, set this in `~/.config/nvim/lua/config/options.lua`, not in `keymaps.lua`:

```lua
vim.g.mapleader = " "
vim.g.maplocalleader = "\\"
```

### Replace or remove a LazyVim mapping

Define the same keys again in `keymaps.lua`. Your file loads after the defaults, so it wins.

```lua
-- replace <leader>qq
vim.keymap.set("n", "<leader>qq", "<cmd>qa<cr>", { desc = "Quit all" })

-- turn a mapping off
vim.keymap.set("n", "<leader>l", "<nop>", { desc = "Disabled" })

-- remove it completely (errors if that mapping does not exist)
vim.keymap.del("n", "<leader>l")
```

Check the result with `:verbose map <leader>qq`. The last line of the output is the file that defined it.

### Same idea in Vimscript

If a config is still `init.vim` instead of Lua:

```vim
" noremap = do not recurse; <silent> = do not echo
nnoremap <silent> <leader>w :w<CR>
inoremap jk <Esc>
```

Prefer `vim.keymap.set` in `lua/config/keymaps.lua` on a LazyVim install. `~/.config/nvim` for LazyVim is Lua (`init.lua`), not `init.vim`.

