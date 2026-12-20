---
title: Neovim + Lua
description: Learning a language by updating an editor
date: 26-11-2026
tags:
  - tech
  - setup
  - learning
---

I use Neovim...
Not very professionally....
But it's fun. And I've gotten used to some of the keybindings
and they do genuinely feel fun.

Recently (today) my exams ended.
And so I thought: why not edit my Neovim editor?
For the past few months I had switched over to using
[LazyVim](https://www.lazyvim.org/)
And this editor... is genuinely SOOO good. It comes preset
with a lot of really powerful features from the get-go without ANY worry
or extra setup needed. The only setup I did was for me to have a few
extra plugins for better markdown support and ... that's it!
All the languages, all the editor support and all was handled beautifully.
Animated, fast, lots of features, buffers and SOOO much more

But.
It wasn't without its faults,
LazyVim.... is bloated. And in a few cases I felt it was.. laggy.
And I VERY MUCH HATE lag.
So I decided. I wanted to try to improve the setup.
And that was by stripping LazyVim of all the things I didn't need.
And on my quest I came across [NvChad](https://nvchad.com/).
Uses Lazy as a package manager (which is asynchronous and so MUCH nicer)
And it doesn't ship with all the bloat while still remaining pretty powerful.

But... I didn't fully ditch LazyVim either.
I kept BOTH. For fun.
`lv` opens LazyVim, `chad` opens NvChad, and they live side by side in one repo:
[KidCoderT/nvim.setup](https://github.com/KidCoderT/nvim.setup).
NvChad is where I did all the tinkering (that cool dashboard!!).
LazyVim just got a few small plugins on top, mostly the same ones I added to NvChad.

So this blog mainly focuses on NvChad, because LazyVim I barely configured.
NvChad is a great base (fast, good looking, and it already wires up LSP, completion, Telescope and themes),
but I wanted a few more things:

- a dashboard that shows my GitHub work (and a random Pokémon!!),
- Claude Code running *inside* the editor, with diffs I can accept or reject,
- real language support for Python, Go, TypeScript, Astro, Tailwind, and Lean,
- markdown + LaTeX preview for notes and math,
- a few fixes for Windows quirks and plugins that changed upstream.

And here's how it looks (I use it in the herdr GUI with the pixel-tui layout):

![[nvchad-2.png|NvChad dashboard with the NEOVIM header, shortcuts, recent files, projects and an Axew sprite]]
![[nvchad-3.png|The dashboard with an Escavalier sprite and live GitHub issue and PR sections]]
![[nvchad-1.png|The dashboard with a Wigglytuff sprite]]
![[nvchad-4.png|The dashboard on my laptop in a dark room, with a Typhlosion sprite]]
![[nvchad-5.png]]
![[nvchad-telescope.png|NvChad Telescope finding dashboard.lua, with the file previewed on the right]]

Everything below lives in [the repo](https://github.com/KidCoderT/nvim.setup). Feel free to copy any piece of it. Every NvChad section ends with a **How to add it** block that has the full file and the steps to drop it into your own config. The LazyVim side gets its own short section near the end.

---

## Two configs, one repo

| Command | Opens | Config folder |
|---|---|---|
| `nvim`, `lv` | LazyVim | `lazyvim/` |
| `chad`, `nvchad` | NvChad | `nvchad/` |

Neovim picks its config folder from the `NVIM_APPNAME` environment variable:

- not set → `%LOCALAPPDATA%\nvim`
- `nvim-chad` → `%LOCALAPPDATA%\nvim-chad`

Both of those are **directory junctions** (Windows folder shortcuts) that point into the repo. So there's only ever one copy of each config, and plugin data stays outside git in the `-data` folders:

```
%LOCALAPPDATA%\
├── nvim-configs\      ← the repo
│   ├── lazyvim\
│   ├── nvchad\
│   └── bin\           ← lv / chad / nvchad
├── nvim       ⇒ nvim-configs\lazyvim
├── nvim-chad  ⇒ nvim-configs\nvchad
├── nvim-data\         ← LazyVim plugins, Mason (not in git)
└── nvim-chad-data\    ← NvChad plugins, Mason (not in git)
```

The commands just set `NVIM_APPNAME` for one run:

`bin/chad.cmd`

```bat
@echo off
setlocal
set "NVIM_APPNAME=nvim-chad"
nvim %*
```

`bin/lv.cmd` is the same file with `set "NVIM_APPNAME="`. `nvchad.cmd` is a copy of `chad.cmd`.

If you'd rather have PowerShell functions than `.cmd` files:

`bin/aliases.ps1`

```powershell
function lv   { Remove-Item env:NVIM_APPNAME -ErrorAction SilentlyContinue; nvim @args }
function chad { $env:NVIM_APPNAME = 'nvim-chad'; try { nvim @args } finally { Remove-Item env:NVIM_APPNAME } }
Set-Alias nvchad chad
```

### How to add it

```powershell
cd $env:LOCALAPPDATA
git clone https://github.com/KidCoderT/nvim.setup nvim-configs
New-Item -ItemType Junction -Path nvim      -Target "$env:LOCALAPPDATA\nvim-configs\lazyvim"
New-Item -ItemType Junction -Path nvim-chad -Target "$env:LOCALAPPDATA\nvim-configs\nvchad"
[Environment]::SetEnvironmentVariable('Path', [Environment]::GetEnvironmentVariable('Path','User') + ";$env:LOCALAPPDATA\nvim-configs\bin", 'User')
```

Open a new terminal and run `lv` or `chad`. lazy.nvim installs the plugin versions pinned in each `lazy-lock.json`.

Want a third config? Put it in `nvim-configs\foo\`, make a `nvim-foo` junction to it, and copy `chad.cmd` to `foo.cmd` with `nvim-foo` in it.

---

## How the NvChad config is laid out

The `nvchad/` folder is NvChad's starter template. NvChad itself is pulled in **as a plugin**, so my files only add or override things.

```
nvchad/
├── init.lua                 -- bootstrap lazy.nvim, load NvChad, load my stuff
├── .luarc.json              -- NEW: lua_ls workspace (knows about vim, Snacks, plugins)
├── lazy-lock.json           -- NEW: pinned plugin versions
└── lua/
    ├── chadrc.lua           -- NvChad UI/theme settings      (edited)
    ├── options.lua          -- vim options                   (stock)
    ├── autocmds.lua         -- autocmds                      (stock)
    ├── mappings.lua         -- my keymaps                    (edited)
    ├── pokemon.lua          -- NEW: picks a random Pokémon for the dashboard
    ├── configs/
    │   ├── lazy.lua         -- lazy.nvim options             (edited)
    │   ├── lspconfig.lua    -- language servers              (rewritten)
    │   └── conform.lua      -- formatters                    (rewritten)
    └── plugins/
        ├── init.lua         -- conform, lspconfig, treesitter (edited)
        ├── dashboard.lua    -- NEW: snacks.nvim dashboard
        ├── github.lua       -- NEW: lazygit + GitHub pickers
        ├── ai.lua           -- NEW: Claude Code + herdr
        ├── file_explorer.lua-- NEW: mini.files
        ├── helpers.lua      -- NEW: wilder.nvim cmdline popup
        ├── markdown_math.lua-- NEW: mdkite preview + $$ pairs
        ├── lean.lua         -- NEW: Lean 4 theorem prover
        └── misc.lua         -- NEW: solarized-osaka (spare theme)
```

A few notes:

- **Every file in `lua/plugins/` is auto-loaded.** `init.lua` calls `{ import = "plugins" }`, so dropping a new file in there is all it takes to add a plugin.
- **It runs as a separate app.** The config dir is `nvim-chad` and plugin data lives in `nvim-chad-data`, so `chad` launches it with `NVIM_APPNAME=nvim-chad` (see [Two configs, one repo](#two-configs-one-repo)). LazyVim stays untouched.
- **`lazy-lock.json` is committed.** Every plugin is pinned to a commit, so the setup can be rebuilt exactly.
- **`.luarc.json`** points `lua_ls` at the Neovim runtime, NvChad's types, lazy.nvim, snacks.nvim, and lean.nvim. I get completion and no "undefined global `vim`/`Snacks`" warnings when editing the config. It's a JSON file, not Lua, so VS Code's Lua extension reads it too.

### How to add it

Create `.luarc.json` in the config root. Swap the paths for your own: the first is your Neovim install's `share/nvim/runtime/lua`, and the rest are under your data dir (`:echo stdpath("data")`). Swap `<you>` for your Windows username.

`.luarc.json`

```json
{
  "runtime.version": "LuaJIT",
  "diagnostics.globals": ["vim", "Snacks"],
  "workspace.checkThirdParty": false,
  "workspace.library": [
    "C:/tools/neovim/nvim-win64/share/nvim/runtime/lua",
    "C:/Users/<you>/AppData/Local/nvim-chad-data/lazy/ui/nvchad_types",
    "C:/Users/<you>/AppData/Local/nvim-chad-data/lazy/lazy.nvim/lua/lazy",
    "C:/Users/<you>/AppData/Local/nvim-chad-data/lazy/snacks.nvim",
    "C:/Users/<you>/AppData/Local/nvim-chad-data/lazy/lean.nvim",
    "${3rd}/luv/library"
  ]
}
```

---

## 1. Foundation

### 1.1 Boot order (`init.lua`)

The stock flow is unchanged: set the leader to **Space**, bootstrap lazy.nvim, load NvChad `v2.5`, import my plugins, apply the theme cache, then options, autocmds, and mappings.

I added one thing at the very top, **before** NvChad loads:

- A `BufAdd` autocmd that drops invalid buffers from `vim.t.bufs`.
  - Why: NvChad's tabufline reads `vim.t.bufs[1]` without checking that it still exists. The snacks dashboard can wipe buffer 1, and then tabufline throws an error the moment you open a file.
  - It's registered first so it runs before NvChad's own handler.

### 1.2 lazy.nvim (`configs/lazy.lua`)

- `defaults.lazy = true`: stock NvChad. Plugins load only when something triggers them.
- **New:** `change_detection = { enabled = true, notify = false }`
  - lazy.nvim still reloads when I save a plugin spec, but stops popping up a notification every time.

### 1.3 Theme (`chadrc.lua`)

- Theme: **`onedark` → `rosepine`**.
- **`transparency = true`**: the terminal background shows through.
- Also cleaned up the stray trailing whitespace and tabs in the file.

`misc.lua` also installs [solarized-osaka.nvim](https://github.com/craftzdog/solarized-osaka.nvim) with `transparent = true`. It stays lazy and unused. It's there in case I want to switch themes.

### How to add it

1. Replace `init.lua` in the config root. The only new part is the `BufAdd` autocmd at the top. It **has to come before** the `require("lazy").setup` call.

`init.lua`

```lua
vim.g.base46_cache = vim.fn.stdpath "data" .. "/base46/"
vim.g.mapleader = " "

-- drop wiped buffers before NvChad's tabufline reads vim.t.bufs[1]
vim.api.nvim_create_autocmd("BufAdd", {
  callback = function()
    if vim.t.bufs then
      vim.t.bufs = vim.tbl_filter(vim.api.nvim_buf_is_valid, vim.t.bufs)
    end
  end,
})

-- bootstrap lazy and all plugins
local lazypath = vim.fn.stdpath "data" .. "/lazy/lazy.nvim"

if not vim.uv.fs_stat(lazypath) then
  local repo = "https://github.com/folke/lazy.nvim.git"
  vim.fn.system { "git", "clone", "--filter=blob:none", repo, "--branch=stable", lazypath }
end

vim.opt.rtp:prepend(lazypath)

local lazy_config = require "configs.lazy"

-- load plugins
require("lazy").setup({
  {
    "NvChad/NvChad",
    lazy = false,
    branch = "v2.5",
    import = "nvchad.plugins",
  },

  { import = "plugins" },
}, lazy_config)

-- load theme
dofile(vim.g.base46_cache .. "defaults")
dofile(vim.g.base46_cache .. "statusline")

require "options"
require "autocmds"

vim.schedule(function()
  require "mappings"
end)
```

2. Replace `lua/configs/lazy.lua`. The new part is the `change_detection` block.

`lua/configs/lazy.lua`

```lua
return {
  defaults = { lazy = true },
  install = { colorscheme = { "nvchad" } },
  change_detection = {
    enabled = true,
    notify = false,
  },

  ui = {
    icons = {
      ft = "",
      lazy = "󰂠 ",
      loaded = "",
      not_loaded = "",
    },
  },

  performance = {
    rtp = {
      disabled_plugins = {
        "2html_plugin",
        "tohtml",
        "getscript",
        "getscriptPlugin",
        "gzip",
        "logipat",
        "netrw",
        "netrwPlugin",
        "netrwSettings",
        "netrwFileHandlers",
        "matchit",
        "tar",
        "tarPlugin",
        "rrhelper",
        "spellfile_plugin",
        "vimball",
        "vimballPlugin",
        "zip",
        "zipPlugin",
        "tutor",
        "rplugin",
        "syntax",
        "synmenu",
        "optwin",
        "compiler",
        "bugreport",
        "ftplugin",
      },
    },
  },
}
```

3. Replace `lua/chadrc.lua`, then run `:lua require("base46").load_all_highlights()` (or restart) so the theme recompiles. You can also pick a theme live with `<leader>th`.

`lua/chadrc.lua`

```lua
---@type ChadrcConfig
local M = {}

M.base46 = {
  theme = "rosepine",
  transparency = true,
}

return M
```

All available options are in NvChad's [nvconfig.lua](https://github.com/NvChad/ui/blob/v3.0/lua/nvconfig.lua).

4. Optional spare theme: create `lua/plugins/misc.lua`. To actually use it, uncomment `lazy = false` and `priority = 1000`, then run `:colorscheme solarized-osaka`.

`lua/plugins/misc.lua`

```lua
return {
  {
    "craftzdog/solarized-osaka.nvim",
    -- lazy = false,
    -- priority = 1000,
    opts = {
      transparent = true,
    },
  },
}
```

---

## 2. Keymaps (`mappings.lua`)

NvChad's defaults still apply (`;` enters command mode, `jk` leaves insert mode, and so on). These are mine on top:

| Keys | Mode | Action | Notes |
|---|---|---|---|
| `J` / `K` | visual | Move selection down / up | Re-indents as it moves (`gv=gv`) |
| `<leader>p` | visual | Paste without losing the register | Deletes into `"_`, the black hole |
| `<leader>re` | normal | `:restart` Neovim | Uses Neovim's built-in `:restart` |
| `<leader>u` | normal | Undo tree | Neovim 0.12's built-in `nvim.undotree`, no plugin needed |
| `` <C-`> `` | normal, terminal | Toggle a horizontal terminal | Replaces NvChad's `<A-v>`, which I removed |
| `<C-;>` | terminal | Leave terminal mode | Easier than `<C-\><C-n>` |
| `<leader>fh` | normal | Telescope help tags | Fixed version, see below |
| `grf`, `<leader>F` | normal, visual | Format buffer (async) | Defined in `plugins/init.lua` |

Two of these need extra explanation:

- **`` <C-`> `` and `<C-;>` on Windows.** By default, Windows Terminal sends nothing for these key combos. I added `sendInput` actions in Windows Terminal's `settings.json` that send CSI-u sequences (`\e[96;5u` and `\e[59;5u`). Neovim understands those. Without that step, these two maps do nothing.
- **`<leader>fh` help fix.** Telescope's help picker lists docs from *every* installed plugin, including ones lazy.nvim hasn't loaded. But `:help` can only open a tag once its plugin is on the runtimepath, so picking one of those tags failed. My version checks the selected help file. If it lives under `lazy/<plugin>/doc/` and that plugin isn't loaded, it loads the plugin first and then opens the tag.

Try it:
- Select a few lines with `V`, press `J` a few times.
- `<leader>fh`, search `snacks`, open any tag. It works even if snacks hasn't been used yet.

### How to add it

1. Replace `lua/mappings.lua`. NvChad loads it inside `vim.schedule`, after its own maps, which is why `vim.keymap.del` can remove `<A-v>`.

`lua/mappings.lua`

```lua
require "nvchad.mappings"

local map = vim.keymap.set

map("n", ";", ":", { desc = "CMD enter command mode" })
map("i", "jk", "<ESC>")

map("v", "K", ":m '<-2<CR>gv=gv")
map("v", "J", ":m '>+1<CR>gv=gv")

map("x", "<leader>p", [["_dP]], { desc = "paste without copying what was in place" })
map("n", "<leader>re", "<CMD>restart<CR>", { desc = "Restart neovim :restart" })

vim.cmd "packadd nvim.undotree"
map("n", "<leader>u", require("undotree").open, { desc = "Undo tree" })

-- ctrl+` toggles a horizontal terminal (replaces NvChad's <A-v>)
vim.keymap.del({ "n", "t" }, "<A-v>")
local function hterm()
  require("nvchad.term").toggle { pos = "sp", id = "htoggleTerm" }
end
map({ "n", "t" }, "<C-`>", hterm, { desc = "terminal toggle horizontal" })
map("t", "<C-;>", "<C-\\><C-n>", { desc = "terminal exit to normal mode" })

-- load a lazy plugin before opening one of its help tags
map("n", "<leader>fh", function()
  require("telescope.builtin").help_tags {
    attach_mappings = function()
      require("telescope.actions.set").select:enhance {
        pre = function()
          local e = require("telescope.actions.state").get_selected_entry()
          local name = e and e.filename and e.filename:match "[/\\]lazy[/\\]([^/\\]+)[/\\]doc[/\\]"
          local p = name and require("lazy.core.config").plugins[name]
          if p and not p._.loaded then
            require("lazy").load { plugins = { name } }
          end
        end,
      }
      return true
    end,
  }
end, { desc = "telescope help page" })
```

2. **Windows Terminal only:** open Settings → *Open JSON file* and add these two entries to the `"actions"` array. Without them, `` <C-`> `` and `<C-;>` never reach Neovim.

```jsonc
"actions": [
  { "command": { "action": "sendInput", "input": "\u001b[96;5u" }, "keys": "ctrl+`" },
  { "command": { "action": "sendInput", "input": "\u001b[59;5u" }, "keys": "ctrl+;" }
]
```

3. Restart Neovim (or `:restart`) and check with `:map <leader>fh`.

---

## 3. Dashboard (`plugins/dashboard.lua` + `pokemon.lua`)

This is the part I spent the most time on. NvChad's own `nvdash` is off, and [snacks.nvim](https://github.com/folke/snacks.nvim)'s dashboard replaces it.

**Layout: two panes.**

Left pane:
- Header, key shortcuts, startup time.
- **A random Pokémon sprite**, with its name and form underneath, e.g. `Pikachu [Normal]`.

Right pane:
- Recent files, recent projects.
- When I'm inside a git repo, three live terminal sections, each refreshed every **5 minutes**:

| Section | Command | Key | Opens |
|---|---|---|---|
| Open Issues | `gh issue list -L 3` | `i` | Snacks GitHub issue picker |
| Open PRs | `gh pr list -L 3` | `P` | Snacks GitHub PR picker |
| Git Status | `git diff --stat` | `G` | lazygit |

- Each section shrinks to fit its output (capped at 6 lines), so an empty issue list doesn't leave a big empty gap. Outside a git repo the three sections are hidden.

**How the Pokémon works.**

- `pokemon.lua` downloads [pokesprite](https://github.com/msikma/pokesprite)'s `pokemon.json` **once**, in the background with `curl`, and caches it in `stdpath("cache")`. It never blocks startup.
- On every launch it picks a random Gen-8 Pokémon *and* a random form (Alolan, Galarian, Gmax...) and builds a `pokeget` command.
  - On the very first launch there's no cache yet, so you get a plain random dex number instead. Forms show up from the next launch on.
- `pokeget` prints the sprite as ANSI half-block characters (`▀▄`), and it has no size flag. So the dashboard:
  1. parses the ANSI colour codes into a pixel grid,
  2. trims empty borders,
  3. scales it with nearest-neighbour: small Pokémon grow to about **16 rows** tall, big ones shrink to **0.8×**, and nothing gets wider than **60** columns,
  4. re-emits it as dashboard text with one highlight group per colour pair.
- Why not just use a snacks `terminal` section? Terminal sections can't be centred exactly. Text sections can.

**Fixes I had to make:**

- **`lazy = false, priority = 1000`.** NvChad makes everything lazy, so without this, snacks never loaded at startup and the dashboard never appeared.
- **Vertically centred panes.** snacks top-aligns both panes. I wrap `Dashboard:render()` so it measures each pane, pads the shorter one so both are centred, renders, and then removes the padding again.
- **Statusline comes back.** snacks sets `laststatus=0` on the dashboard. A `SnacksDashboardOpened` autocmd sets it back to `3`, NvChad's global statusline.

Needs: `pokeget`, `gh` (logged in), `git`, `curl`, `lazygit` on your `PATH`.

### How to add it

1. Install the CLI tools:

```powershell
cargo install pokeget          # the sprite printer
winget install GitHub.cli      # then: gh auth login
winget install JesseDuffield.lazygit
```

2. Create `lua/pokemon.lua`. It picks the Pokémon and builds the `pokeget` command.

`lua/pokemon.lua`

```lua
local URL = "https://raw.githubusercontent.com/msikma/pokesprite/master/data/pokemon.json"
local CACHE = vim.fn.stdpath "cache" .. "/pokemon.json"

---@class Pokemon
---@field idx string                                     -- "025"
---@field name { eng: string }
---@field ["gen-8"]? { forms: table<string, table> }      -- "$" is the default form

---@alias PokemonData table<string, Pokemon>              -- keyed by dex number

math.randomseed(vim.uv.hrtime())

local M = {}

---@return PokemonData?
local function load_cache()
  local f = io.open(CACHE)
  if not f then
    return nil
  end
  local ok, data = pcall(vim.json.decode, f:read "*a")
  f:close()
  return ok and data or nil
end

-- async, so startup never waits on the network
local function download()
  vim.system({ "curl", "-fsSL", "-o", CACHE, URL }, {}, function(res)
    if res.code ~= 0 then
      vim.schedule(function()
        vim.notify("pokemon.json download failed: " .. (res.stderr or ""), vim.log.levels.WARN)
      end)
    end
  end)
end

---@param data PokemonData
---@return string idx, string name, string form
local function pick(data)
  ---@type Pokemon[]
  local pool = vim.tbl_filter(function(p)
    return p["gen-8"] ~= nil
  end, vim.tbl_values(data))

  local mon = pool[math.random(#pool)]
  local forms = vim.tbl_keys(mon["gen-8"].forms)
  local form = forms[math.random(#forms)]
  return mon.idx, mon.name.eng, form == "$" and "" or form
end

---@return string cmd, string details
function M.command()
  local data = load_cache()
  if not data then
    download() -- first launch: plain random mon, forms from the next launch
    return ("pokeget %d --hide-name"):format(math.random(1, 898)), "%RANDOM%"
  end
  local idx, name, form = pick(data)
  return ("pokeget %s --form %q --hide-name"):format(idx, form), ("%s [%s]"):format(name, form ~= "" and form or "Normal")
end

return M
```

3. Create `lua/plugins/dashboard.lua`. It parses and scales the sprite, defines the snacks dashboard, and patches the pane centring and the statusline.

`lua/plugins/dashboard.lua`

```lua
-- pokeget has no size flag: parse its half-block ANSI into pixels, scale (nearest neighbour),
-- and re-emit as dashboard text so snacks can center it exactly (a terminal section can't)
local function pokemon()
  local px, w = {}, 0 -- px[y][x] = "#rrggbb" | nil
  local cmd, details = require("pokemon").command()
  for _, line in ipairs(vim.fn.systemlist(cmd)) do
    local top, bot, x, fg, bg, i = {}, {}, 0, nil, nil, 1
    while i <= #line do
      local s, e, kind, r, g, b = line:find("^\27%[(%d+);2;(%d+);(%d+);(%d+)m", i)
      if s then
        local c = ("#%02x%02x%02x"):format(r, g, b)
        if kind == "38" then
          fg = c
        else
          bg = c
        end
        i = e + 1
      elseif line:find("^\27%[0m", i) then
        fg, bg, i = nil, nil, i + 4
      else
        local ch = line:match("^[\1-\127\194-\244][\128-\191]*", i) or line:sub(i, i)
        x = x + 1
        if ch == "▄" then
          top[x], bot[x] = bg, fg
        elseif ch == "▀" then
          top[x], bot[x] = fg, bg
        else
          top[x], bot[x] = bg, bg
        end
        i = i + #ch
      end
    end
    w = math.max(w, x)
    px[#px + 1], px[#px + 2] = top, bot
  end

  -- trim empty borders
  local x0, x1, y0, y1 = math.huge, 0, math.huge, 0
  for y, row in ipairs(px) do
    for x = 1, w do
      if row[x] then
        x0, x1, y0, y1 = math.min(x0, x), math.max(x1, x), math.min(y0, y), math.max(y1, y)
      end
    end
  end
  if x1 == 0 then
    return { { "" } }, ""
  end
  -- small mons grow to ~32px (16 rows) tall, big ones shrink to 0.8; never wider than the pane
  local h = y1 - y0 + 1
  local scale = math.min(h < 40 and 32 / h or 0.8, 60 / (x1 - x0 + 1))
  local W, H = math.floor((x1 - x0 + 1) * scale), math.floor((y1 - y0 + 1) * scale)
  local function at(x, y)
    return px[y0 + math.floor((y - 1) / scale)][x0 + math.floor((x - 1) / scale)]
  end

  local out = {}
  for y = 1, H, 2 do
    if y > 1 then
      out[#out + 1] = { "\n" }
    end
    for x = 1, W do
      local t, b = at(x, y), y + 1 <= H and at(x, y + 1) or nil
      if not t and not b then
        out[#out + 1] = { " " }
      else
        local hl = ("Poke%s%s"):format((t or "x"):sub(2), (b or "x"):sub(2))
        vim.api.nvim_set_hl(0, hl, { fg = b or t, bg = b and t or nil })
        out[#out + 1] = { b and "▄" or "▀", hl = hl }
      end
    end
  end
  return out, details
end

return {
  {
    "folke/snacks.nvim",
    -- NvChad sets defaults.lazy = true, so without this snacks never loads at startup
    lazy = false,
    priority = 1000,
    config = function(_, opts)
      local D = require("snacks.dashboard").Dashboard
      local render = D.render

      function D:render()
        local heights, tallest = {}, 0
        for i, pane in ipairs(self.panes) do
          local height = 0
          for _, item in ipairs(pane) do
            height = height + #self:format(item)
          end
          heights[i] = height
          tallest = math.max(tallest, height)
        end

        local padded = {}
        for i, pane in ipairs(self.panes) do
          local top = math.floor((tallest - heights[i]) / 2)
          if top > 0 and heights[i] > 0 then
            table.insert(pane, 1, { text = " ", padding = top - 1 })
            padded[#padded + 1] = pane
          end
        end

        local ok, err = pcall(render, self)
        for _, pane in ipairs(padded) do
          table.remove(pane, 1)
        end
        if not ok then
          error(err, 0)
        end
      end

      -- snacks forces laststatus=0 on the startup dashboard; bring NvChad's global statusline back
      vim.api.nvim_create_autocmd("User", {
        pattern = "SnacksDashboardOpened",
        callback = function()
          vim.o.laststatus = 3
        end,
      })

      require("snacks").setup(opts)
    end,

    ---@type snacks.Config
    opts = {
      dashboard = {
        enabled = true,
        sections = {
          { section = "header" },
          { section = "keys", padding = 1 },
          { section = "startup", padding = 1 },
          function()
            local sprite, details = pokemon()
            return {
              { text = sprite, align = "center", padding = 1 },
              { text = { { details, hl = "SnacksDashboardDesc" } }, align = "center", padding = 1 },
            }
          end,
          { pane = 2, icon = " ", title = "Recent Files", section = "recent_files", indent = 2, padding = 1 },
          { pane = 2, icon = " ", title = "Projects", section = "projects", indent = 2, padding = 1 },
          function()
            local in_git = Snacks.git.get_root() ~= nil

            local cmds = {
              {
                icon = " ",
                title = "Open Issues",
                cmd = "gh issue list -L 3",
                key = "i",
                action = function()
                  Snacks.picker.gh_issue()
                end,
                height = 6,
              },
              {
                icon = " ",
                title = "Open PRs",
                cmd = "gh pr list -L 3",
                key = "P",
                action = function()
                  Snacks.picker.gh_pr()
                end,
                height = 6,
              },
              {
                icon = " ",
                title = "Git Status",
                cmd = "git --no-pager diff --stat -B -M -C",
                key = "G",
                action = function()
                  Snacks.lazygit()
                end,
                height = 6,
              },
            }

            -- shrink each section to its output (max 6 lines)
            for _, c in ipairs(cmds) do
              c.height = in_git and math.max(1, math.min(#vim.fn.systemlist(c.cmd), c.height)) or 1
            end

            return vim.tbl_map(function(cmd)
              return vim.tbl_extend("force", {
                pane = 2,
                section = "terminal",
                enabled = in_git,
                padding = 1,
                ttl = 5 * 60,
                indent = 3,
              }, cmd)
            end, cmds)
          end,
        },
      },
    },
  },
}
```

4. Add the `BufAdd` guard from section 1 to `init.lua`, or tabufline will throw errors when the dashboard closes.
5. Restart. The first launch downloads `pokemon.json` in the background, so forms appear from the second launch on. To get the dashboard back, run `:lua Snacks.dashboard()`.

---

## 4. Git & GitHub (`plugins/github.lua`)

This builds on the same snacks.nvim spec, adding `lazygit`, `gh`, and `picker`. NvChad's gitsigns still handles the signs in the gutter.

| Keys | Action |
|---|---|
| `<leader>gg` | lazygit |
| `<leader>gl` | lazygit log |
| `<leader>gi` / `<leader>gI` | GitHub issues: open / all |
| `<leader>gp` / `<leader>gP` | GitHub PRs: open / all |

- Why: I can triage issues and review PRs without leaving the editor. Combined with the dashboard, opening Neovim in a repo shows me what needs attention right away.

### How to add it

Create `lua/plugins/github.lua`. lazy.nvim merges it with the snacks spec in `dashboard.lua`, so the `opts` tables combine and snacks is still set up only once. You need `gh auth login` and `lazygit` on `PATH`.

`lua/plugins/github.lua`

```lua
return {
  {
    "folke/snacks.nvim",
    ---@type snacks.Config
    opts = {
      lazygit = { enabled = true },
      gh = { enabled = true },
      picker = { enabled = true },
    },
    keys = {
      { "<leader>gg", function() Snacks.lazygit() end, desc = "Lazygit" },
      { "<leader>gl", function() Snacks.lazygit.log() end, desc = "Lazygit log" },
      { "<leader>gi", function() Snacks.picker.gh_issue() end, desc = "GitHub Issues (open)" },
      { "<leader>gI", function() Snacks.picker.gh_issue { state = "all" } end, desc = "GitHub Issues (all)" },
      { "<leader>gp", function() Snacks.picker.gh_pr() end, desc = "GitHub Pull Requests (open)" },
      { "<leader>gP", function() Snacks.picker.gh_pr { state = "all" } end, desc = "GitHub Pull Requests (all)" },
    },
  },
}
```

---

## 5. Agentic coding (`plugins/ai.lua`)

### 5.1 Claude Code

[claudecode.nvim](https://github.com/coder/claudecode.nvim) runs Claude Code in a split and connects it to Neovim the same way the VS Code extension does. Claude sees my current selection and open files. When it edits a file, the change shows up as a **native Neovim diff** that I accept or reject.

| Keys | Action |
|---|---|
| `<leader>ac` | Toggle Claude |
| `<leader>af` | Focus Claude |
| `<leader>ar` | Resume a past session (`--resume`) |
| `<leader>aC` | Continue the last session (`--continue`) |
| `<leader>am` | Pick a model |
| `<leader>ab` | Add the current buffer to context |
| `<leader>as` | Visual: send selection · file tree: add file |
| `<leader>aa` / `<leader>ad` | Accept / deny Claude's diff |

- **The `cmd = { ... }` list matters.** If a plugin spec only has `keys`, lazy.nvim doesn't load it until you press one of those keys. That meant `:ClaudeCode` didn't exist on a fresh start. Listing the commands makes lazy.nvim create stubs for them that load the plugin on first use.
- `<leader>as` works in NvimTree, neo-tree, oil, mini.files, netrw, and the snacks explorer.

### 5.2 herdr

[herdr.nvim](https://github.com/raymondware/herdr.nvim) is a toggle terminal plus an agent status view.

| Keys | Action |
|---|---|
| `<C-g>` | Toggle herdr terminal |
| `<leader>ha` | Agent status |

- **Loaded on `VeryLazy`, not on a command.** lazy.nvim only adds a plugin to the runtimepath once it loads. With command-based loading, `:checkhealth herdr` said "no healthcheck found" and the lualine component stayed empty.
- **`keymaps = { toggle = false }`.** lazy's `keys` owns `<C-g>`. If herdr's setup *also* mapped it, there'd be two owners racing for the same key.
- **`agents = { auto_start = false }`.** It loads early, but doesn't start polling in the background until I ask for it.

Try it:
- Open a file, select a function, `<leader>as`, and ask Claude to refactor it. Review the diff, then `<leader>aa` or `<leader>ad`.

### How to add it

1. Install the [Claude Code CLI](https://docs.claude.com/en/docs/claude-code) so `claude` is on `PATH`. Install herdr too if you want the second plugin; otherwise delete its spec.
2. Create `lua/plugins/ai.lua`:

`lua/plugins/ai.lua`

```lua
return {
  {
    "coder/claudecode.nvim",
    dependencies = { "folke/snacks.nvim" },
    config = true,
    -- so :ClaudeCode exists before any <leader>a key is pressed
    cmd = {
      "ClaudeCode",
      "ClaudeCodeFocus",
      "ClaudeCodeSelectModel",
      "ClaudeCodeAdd",
      "ClaudeCodeSend",
      "ClaudeCodeTreeAdd",
      "ClaudeCodeStatus",
      "ClaudeCodeStart",
      "ClaudeCodeStop",
      "ClaudeCodeOpen",
      "ClaudeCodeClose",
      "ClaudeCodeDiffAccept",
      "ClaudeCodeDiffDeny",
      "ClaudeCodeCloseAllDiffs",
    },
    keys = {
      { "<leader>a", nil, desc = "AI/Claude Code" },
      { "<leader>ac", "<cmd>ClaudeCode<cr>", desc = "Toggle Claude" },
      { "<leader>af", "<cmd>ClaudeCodeFocus<cr>", desc = "Focus Claude" },
      { "<leader>ar", "<cmd>ClaudeCode --resume<cr>", desc = "Resume Claude" },
      { "<leader>aC", "<cmd>ClaudeCode --continue<cr>", desc = "Continue Claude" },
      { "<leader>am", "<cmd>ClaudeCodeSelectModel<cr>", desc = "Select Claude model" },
      { "<leader>ab", "<cmd>ClaudeCodeAdd %<cr>", desc = "Add current buffer" },
      { "<leader>as", "<cmd>ClaudeCodeSend<cr>", mode = "v", desc = "Send to Claude" },
      { "<leader>aa", "<cmd>ClaudeCodeDiffAccept<cr>", desc = "Accept diff" },
      { "<leader>ad", "<cmd>ClaudeCodeDiffDeny<cr>", desc = "Deny diff" },
      {
        "<leader>as",
        "<cmd>ClaudeCodeTreeAdd<cr>",
        desc = "Add file",
        ft = { "NvimTree", "neo-tree", "oil", "minifiles", "netrw", "snacks_picker_list" },
      },
    },
  },
  {
    "raymondware/herdr.nvim",
    event = "VeryLazy", -- so :checkhealth herdr and the statusline work before first use
    keys = {
      {
        "<C-g>",
        function()
          require("herdr").toggle()
        end,
        desc = "herdr: toggle terminal",
      },
      {
        "<leader>ha",
        function()
          require("herdr").agents()
        end,
        desc = "herdr: agent status",
      },
    },
    config = function()
      require("herdr").setup {
        keymaps = { toggle = false }, -- `keys` above owns <C-g>
        agents = { auto_start = false }, -- no polling until I ask
      }
    end,
  },
}
```

3. Restart, run `:ClaudeCode`, and check the connection with `:ClaudeCodeStatus`. For herdr, run `:checkhealth herdr`.

---

## 6. Navigation (`plugins/file_explorer.lua`)

- NvChad's **nvim-tree** (`<C-n>`) and **Telescope** (`<leader>ff`, `<leader>fw`, ...) are unchanged.
- **New:** [mini.files](https://github.com/nvim-mini/mini.files) on `<leader>fe`. It's a Miller-column explorer where you rename, move, or delete files by editing the listing like a normal buffer, then saving with `=`. I find it faster than a tree for quick file shuffling.

### How to add it

Create `lua/plugins/file_explorer.lua`. It loads on the first `<leader>fe`. Inside the explorer: `l`/`h` go in/out, `g?` shows help, `=` saves your edits.

`lua/plugins/file_explorer.lua`

```lua
return {
  {
    "nvim-mini/mini.files",
    version = "*",
    opts = {},
    keys = {
      {
        "<leader>fe",
        function()
          require("mini.files").open()
        end,
        desc = "Open mini.files",
      },
    },
  },
}
```

### 6.1 Cmdline popup (`plugins/helpers.lua`)

- [wilder.nvim](https://github.com/gelguy/wilder.nvim) shows a rounded popup with suggestions while I type `:` commands or `/` `?` searches.
- `lazy = false`, because it has to be ready before the first `:`.

#### How to add it

Create `lua/plugins/helpers.lua`:

`lua/plugins/helpers.lua`

```lua
return {
  {
    "gelguy/wilder.nvim",
    lazy = false,
    config = function()
      local wilder = require "wilder"
      wilder.setup { modes = { ":", "/", "?" } }

      wilder.set_option("pipeline", {
        wilder.branch(wilder.cmdline_pipeline(), wilder.search_pipeline()),
      })

      wilder.set_option(
        "renderer",
        wilder.popupmenu_renderer(wilder.popupmenu_border_theme {
          border = "rounded",
          highlighter = wilder.basic_highlighter(),
        })
      )
    end,
  },
}
```

---

## 7. Syntax: Treesitter (`plugins/init.lua`)

nvim-treesitter's `main` branch is a rewrite. It **removed** `ensure_installed`, the `highlight` option, and `:TSInstallAll`, which NvChad's default spec relies on. So I override the spec:

- `lazy = false`: the `main` branch doesn't support lazy-loading.
- `build = ":TSUpdate"`, replacing NvChad's build step, which called the removed command.
- Manually load NvChad's `syntax` and `treesitter` highlight caches. NvChad's old spec used to do this.
- Install parsers: **lua, luadoc, printf, vim, vimdoc, html, css, markdown, markdown_inline, latex**.
- A `FileType` autocmd runs `vim.treesitter.start()` on every buffer. It's wrapped in `pcall`, so filetypes without a parser are skipped silently.

Needs: `tree-sitter-cli` (`:MasonInstall tree-sitter-cli`).

### How to add it

1. `:MasonInstall tree-sitter-cli`. Building parsers also needs a C compiler on `PATH` (e.g. `winget install zig.zig` or MSVC build tools).
2. Replace `lua/plugins/init.lua`. It holds the treesitter override, plus the conform keymaps and the lspconfig hook used in section 8.

`lua/plugins/init.lua`

```lua
return {
  {
    "stevearc/conform.nvim",
    opts = require "configs.conform",
    keys = {
      {
        "grf",
        function()
          require("conform").format { async = true }
        end,
        mode = "",
        desc = "Format buffer",
      },
      {
        "<leader>F",
        function()
          require("conform").format { async = true }
        end,
        mode = "",
        desc = "Format buffer",
      },
    },
  },

  {
    "neovim/nvim-lspconfig",
    config = function()
      require "configs.lspconfig"
    end,
  },

  -- treesitter `main` branch: no ensure_installed / highlight opts anymore
  {
    "nvim-treesitter/nvim-treesitter",
    lazy = false,
    build = ":TSUpdate",
    config = function()
      dofile(vim.g.base46_cache .. "syntax")
      dofile(vim.g.base46_cache .. "treesitter")

      require("nvim-treesitter").install {
        "lua", "luadoc", "printf", "vim", "vimdoc",
        "html", "css",
        "markdown", "markdown_inline", "latex",
      }
      vim.api.nvim_create_autocmd("FileType", {
        callback = function(ev)
          pcall(vim.treesitter.start, ev.buf) -- skips filetypes without a parser
        end,
      })
    end,
  },
}
```

3. Restart, then run `:TSUpdate`. To add a language, put its parser name in the `install { ... }` list. Check with `:checkhealth nvim-treesitter`.

---

## 8. Code smarts

### 8.1 Language servers (`configs/lspconfig.lua`)

NvChad's defaults still provide the completion capabilities, the LSP keymaps (`gd`, `gD`, `<leader>ra`...), and `lua_ls`. I use Neovim 0.11+'s `vim.lsp.config` / `vim.lsp.enable` API instead of the old `lspconfig.x.setup{}`.

| Server | Language | Tweaks |
|---|---|---|
| `html`, `cssls` | HTML, CSS | stock |
| `basedpyright` | Python | Uses the project's `.venv\Scripts\python.exe` if it exists; type checking `standard` |
| `ruff` | Python | Lint + fixes; **hover disabled** so basedpyright owns hover |
| `gopls` | Go | `completeUnimported`, `usePlaceholders`, `staticcheck`, `gofumpt` |
| `ts_ls` | JS / TS | stock |
| `astro` | Astro | stock (also formats `.astro`) |
| `tailwindcss` | Tailwind | stock |

- **The `.venv` lookup** uses the Windows layout (`Scripts/`, not `bin/`). With it, basedpyright resolves imports in `uv` projects without needing to activate anything first.
- **Inlay hints are on globally.** Toggle with `:lua vim.lsp.inlay_hint.enable(not vim.lsp.inlay_hint.is_enabled())`.

Install the servers through `:Mason`.

#### How to add it

1. Install the servers:

```vim
:MasonInstall basedpyright ruff gopls typescript-language-server astro-language-server tailwindcss-language-server html-lsp css-lsp lua-language-server
```

`gopls` needs Go installed first (`winget install GoLang.Go`).

2. Replace `lua/configs/lspconfig.lua`. `plugins/init.lua` already loads it from the `nvim-lspconfig` spec. Server names match the files in nvim-lspconfig's `lsp/` folder, so adding a server is one more string in `vim.lsp.enable { ... }`.

`lua/configs/lspconfig.lua`

```lua
require("nvchad.configs.lspconfig").defaults()

-- use the project's .venv (Windows layout) so imports resolve
vim.lsp.config("basedpyright", {
  before_init = function(_, config)
    local py = config.root_dir and (config.root_dir .. "/.venv/Scripts/python.exe")
    if py and vim.uv.fs_stat(py) then
      config.settings.python = vim.tbl_extend("force", config.settings.python or {}, { pythonPath = py })
    end
  end,
  settings = {
    basedpyright = { analysis = { typeCheckingMode = "standard" } },
  },
})

-- let basedpyright own hover
vim.lsp.config("ruff", {
  on_attach = function(client)
    client.server_capabilities.hoverProvider = false
  end,
})

-- html server crashes on a missing css section, so give it one
vim.lsp.config("html", {
  settings = { css = { lint = { validProperties = {} } } },
})

vim.lsp.config("gopls", {
  settings = {
    gopls = { completeUnimported = true, usePlaceholders = true, staticcheck = true, gofumpt = true },
  },
})

vim.lsp.enable {
  "html",
  "cssls",
  "basedpyright",
  "ruff",
  "gopls",
  "ts_ls",
  "astro",
  "tailwindcss",
}

vim.lsp.inlay_hint.enable(true)
```

3. Open a file and run `:checkhealth vim.lsp` to see which clients attached.

### 8.2 Formatting (`configs/conform.lua`)

| Filetype | Formatters |
|---|---|
| Lua | `stylua` |
| Python | `ruff_organize_imports` → `ruff_format` |
| Go | `goimports` → `gofumpt` |
| JS / TS / JSX / TSX | `prettier` |
| Anything else (e.g. Astro) | the attached LSP |

- **Format-on-save is off, on purpose.** I format with `grf` or `<leader>F`. conform has no `enabled = false` switch: setting `format_on_save` to *any* table turns it on, so the key is simply left out.
- `lsp_format = "fallback"`: if none of the listed formatters are installed, it uses the LSP's formatting instead.

#### How to add it

1. `:MasonInstall stylua prettier goimports gofumpt` (ruff is already installed from 8.1).
2. Replace `lua/configs/conform.lua`. The `grf` / `<leader>F` keys live in the conform spec in `plugins/init.lua` (section 7).

`lua/configs/conform.lua`

```lua
local options = {
  formatters_by_ft = {
    lua = { "stylua" },
    python = { "ruff_organize_imports", "ruff_format" },
    go = { "goimports", "gofumpt" },
    javascript = { "prettier" },
    typescript = { "prettier" },
    javascriptreact = { "prettier" },
    typescriptreact = { "prettier" },
  },

  default_format_opts = {
    lsp_format = "fallback", -- astro & co. use their LSP
  },
}

return options
```

3. Run `:ConformInfo` in a buffer to see which formatter will run. If you want format-on-save after all, add `format_on_save = { timeout_ms = 500 }` to the options and `event = "BufWritePre"` to the conform spec.

### 8.3 Lean 4 (`plugins/lean.lua`)

- [lean.nvim](https://github.com/Julian/lean.nvim) loads only when a `.lean` file is opened.
- `mappings = true` turns on its default keymaps: the infoview, goal display, and Unicode abbreviations like `\alpha` → `α`.

#### How to add it

1. Install Lean through [elan](https://github.com/leanprover/elan), then start a project with `lake new myproj math`.
2. Create `lua/plugins/lean.lua`:

`lua/plugins/lean.lua`

```lua
return {
  "Julian/lean.nvim",
  event = { "BufReadPre *.lean", "BufNewFile *.lean" },
  init = function()
    ---@type lean.Config
    vim.g.lean_config = { mappings = true }
  end,
}
```

3. Open a `.lean` file inside the project. The infoview opens on the right. Run `:checkhealth lean` if it doesn't.

---

## 9. Notes & math (`plugins/markdown_math.lua`)

- [mdkite.nvim](https://github.com/selimacerbas/mdkite.nvim) (+ kitehost.nvim) shows a live markdown preview in the browser. It replaces render-markdown.nvim, which I dropped.
  - `instance_mode = "takeover"`: one browser tab, reused, on port **8421**.
  - Dark theme, **300 ms** debounce, opens the browser automatically.
  - Loads on markdown files or `:MdKite`. `:MdKite` starts the preview; `:MdKite stop`, `refresh`, and `toggle` do what they say.
- [mini.pairs](https://github.com/nvim-mini/mini.pairs): typing `$` inserts `$$` (unless it's escaped as `\$`), for inline LaTeX.
  - Only in markdown and tex buffers, and only for `$`. Brackets and quotes stay with NvChad's nvim-autopairs.
- The `markdown`, `markdown_inline`, and `latex` Treesitter parsers (section 7) handle highlighting.

### How to add it

1. Make sure `markdown`, `markdown_inline`, and `latex` are in the treesitter `install { ... }` list (section 7).
2. Create `lua/plugins/markdown_math.lua`:

`lua/plugins/markdown_math.lua`

```lua
return {
  {
    "selimacerbas/mdkite.nvim",
    dependencies = { "selimacerbas/kitehost.nvim" },
    ft = "markdown",
    cmd = "MdKite",
    opts = {
      instance_mode = "takeover", -- one reused browser tab
      port = 0, -- 0 = auto (8421 for takeover)
      open_browser = true,
      default_theme = "dark",
      debounce_ms = 300,
    },
  },

  -- only `$` -> `$$`, only in markdown/tex; nvim-autopairs keeps the rest
  {
    "nvim-mini/mini.pairs",
    ft = { "markdown", "tex" },
    config = function()
      local function dollar(buf)
        require("mini.pairs").map_buf(buf, "i", "$", {
          action = "closeopen",
          pair = "$$",
          neigh_pattern = "[^\\].",
          register = { cr = false },
        })
      end
      dollar(0) -- the buffer that triggered the load
      vim.api.nvim_create_autocmd("FileType", {
        pattern = { "markdown", "tex" },
        callback = function(ev)
          dollar(ev.buf)
        end,
      })
    end,
  },
}
```

3. Open a `.md` file, run `:MdKite`, and the browser opens on `localhost:8421`. In insert mode, `$` should give you `$|$`.

---

## 10. The LazyVim side (`lazyvim/`)

LazyVim already ships almost everything, so this side is mostly stock. I just added a few small things on top, mostly the same ones as NvChad.

![[lazyvim-dashboard.png|The stock LazyVim dashboard]]
![[lazyvim-which-key.png|LazyVim showing the which-key menu after pressing space, next to colorscheme.lua]]

**Extras** (turned on with `:LazyExtras`, saved in `lazyvim.json`):

| Extra | What it adds |
|---|---|
| `ai.supermaven` | Supermaven inline AI completion |
| `editor.mini-files` | mini.files explorer, same one as NvChad's `<leader>fe` |
| `lang.astro`, `lang.typescript`, `lang.json`, `lang.toml`, `lang.markdown` | LSP, formatters, and parsers for each |
| `util.mini-hipatterns` | Highlights hex colours and `TODO`/`FIX` words inline |

**Same as NvChad:**

- `lua/plugins/lean.lua`: the exact file from [8.3](#83-lean-4-pluginsleanlua).
- `lua/config/keymaps.lua`: the visual `J` / `K` move and `<leader>p` paste from [section 2](#2-keymaps-mappingslua).
- `lua/plugins/markdown_math.lua`: mdkite preview + `$` → `$$`. It's shorter here because LazyVim already loads mini.pairs and still uses `ensure_installed` for treesitter, so I only extend their opts:

`lua/plugins/markdown_math.lua`

```lua
return {
  {
    "nvim-treesitter/nvim-treesitter",
    opts = function(_, opts)
      if type(opts.ensure_installed) == "table" then
        vim.list_extend(opts.ensure_installed, { "markdown", "markdown_inline", "latex" })
      end
    end,
  },

  {
    "selimacerbas/mdkite.nvim",
    dependencies = { "selimacerbas/kitehost.nvim" },
    opts = {
      instance_mode = "takeover",
      open_browser = true,
      default_theme = "dark",
      debounce_ms = 300,
    },
  },

  {
    "nvim-mini/mini.pairs",
    opts = {
      mappings = {
        ["$"] = { action = "closeopen", pair = "$$", neigh_pattern = "[^\\].", register = { cr = false } },
      },
    },
  },
}
```

**Only on LazyVim:**

A pile of colourschemes to flip through with `<leader>uC`:

`lua/plugins/colorscheme.lua`

```lua
return {
  { "savq/melange-nvim" },
  { "folke/tokyonight.nvim", lazy = true, opts = { style = "moon" } },
  { "rose-pine/neovim" },
  { "loctvl842/monokai-pro.nvim", name = "monokai-pro" },
  { "catppuccin/nvim", name = "catppuccin" },
  { "morhetz/gruvbox", name = "gruvbox" },
  { "rebelot/kanagawa.nvim", name = "kanagawa", opts = { theme = "dragon" } },
}
```

TODO comment pickers on `<leader>st` (all) and `<leader>sT` (just TODO/FIX/FIXME):

`lua/plugins/comments.lua`

```lua
return {
  {
    "folke/todo-comments.nvim",
    optional = true,
    keys = {
      { "<leader>st", function() Snacks.picker.todo_comments() end, desc = "Todo" },
      { "<leader>sT", function() Snacks.picker.todo_comments { keywords = { "TODO", "FIX", "FIXME" } } end, desc = "Todo/Fix/Fixme" },
    },
  },
}
```

flash.nvim moved off `s` (I want `s` back as plain substitute) to `<C-S-s>`:

`lua/plugins/updates.lua`

```lua
return {
  {
    "folke/flash.nvim",
    keys = {
      { "s", mode = { "n", "x", "o" }, false },
      { "<C-S-s>", mode = { "n", "x", "o" }, function() require("flash").jump() end, desc = "Flash" },
    },
  },
}
```

The snacks explorer is off, since mini.files does that job:

`lua/plugins/explorer.lua`

```lua
return {
  {
    "folke/snacks.nvim",
    opts = {
      explorer = { enabled = false },
    },
  },
}
```

And one Windows fix. Python tools that Neovim starts print in cp1252 by default, which can't encode `α` or `∫`, so any LaTeX with unicode just silently failed:

`lua/config/options.lua`

```lua
vim.env.PYTHONIOENCODING = "utf-8"
```

---

## External tools checklist

| Tool | Why |
|---|---|
| Neovim **0.12+** | `:restart`, `vim.lsp.config`/`enable` |
| `git`, `curl` | lazy.nvim bootstrap, Pokémon data |
| `gh` (authenticated) | Dashboard issues/PRs, GitHub pickers |
| `lazygit` | `<leader>gg` |
| `pokeget` | Dashboard sprite |
| `claude` (Claude Code CLI) | claudecode.nvim |
| `tree-sitter-cli` | Treesitter `main` branch parser builds |
| A Nerd Font | Icons |
| Windows Terminal `sendInput` actions | `` <C-`> `` and `<C-;>` |
| Mason: `stylua`, `ruff`, `basedpyright`, `gopls`, `goimports`, `gofumpt`, `prettier`, `typescript-language-server`, `astro-language-server`, `tailwindcss-language-server` | LSP + formatting |
| Lean 4 (`elan`) | lean.nvim |
| `bin\` on `PATH` + two junctions | `lv` / `chad` switching |

---

## Wrapping up

NvChad gave me a solid, good-looking base. Most of my changes are about turning the editor into a place where I can see my GitHub work at a glance, talk to an agent without switching windows, and review its diffs like any other code. The rest is fixing things that changed upstream (treesitter `main`, snacks vs. tabufline) and getting keys to work on Windows.

And LazyVim is still there one command away. `lv` when I just want everything to work, `chad` when I want to tinker. Keeping both costs nothing, since each one has its own config and data folder.

If you want to borrow something, the dashboard (`dashboard.lua` + `pokemon.lua`) and the `ai.lua` spec are the most self-contained pieces. Drop them into your own `lua/plugins/` and go. Everything is in [KidCoderT/nvim.setup](https://github.com/KidCoderT/nvim.setup).

Thanks for reading!






