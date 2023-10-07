# Quick Start Guide

This will walk you through the install, light configuration, and basic usage! It's a little less
than quick in the interest of explaining what's necessary and what's not.

## Installation

I'm including an example for lazy.nvim, but any package manager that can pin versions is will work
just as well.

### Dependencies

This plugin has many dependencies if you would like the full experience. Most of these dependencies
are optional and are only necessary if you would like image support.

#### Image.nvim
[Image.nvim](https://github.com/3rd/image.nvim) is a neovim plugin that provides an api for
rendering images. It has a luarock dependency, so go over there to get that working!

#### Python Deps
> [!NOTE]
> It's recommended that you install python packages in a virtual environment as outlined in the
> [venv guide](https://github.com/benlubas/molten-nvim/wiki/virtual_environments)

**Absolutely necessary python packages:**
- [`pynvim`](https://github.com/neovim/pynvim) (for the Remote Plugin API)
- [`jupyter_client`](https://github.com/jupyter/jupyter_client) (for interacting with Jupyter)

**Packages only required for their specific image support:**
- [`cairosvg`](https://cairosvg.org/) (for displaying SVG images)
- [`pnglatex`](https://pypi.org/project/pnglatex/) (for displaying TeX formulas)
    - Note that this has additional, non-pip, dependencies. You need a TeX distribution installed on
    your machine as well as the following executables: `pdftopnm`, `pnmtopng`, `pdfcrop` which you
    can find through your system package manager.
- `plotly` and `kaleido` (for displaying Plotly figures)
- `pyperclip` if you want to use `molten_copy_output`

#### .NET Deps
- `dotnet tool install -g Microsoft.dotnet-interactive`
- `dotnet interactive jupyter install`

> [!NOTE]
> I personally do not use .NET, all the tooling for .NET is working in theory, but hasn't been
> tested by myself. This is something Magma supported, and there's no reason that it shouldn't still
> work, but I'll be able to provide limited help here.

<details>
  <summary>Lazy</summary>

```lua
return {
    {
        "benlubas/molten-nvim",
        dependencies = { "3rd/image.nvim" },
        build = ":UpdateRemotePlugins",
        init = function()
            vim.g.molten_output_window_borders = false
            vim.g.molten_auto_open_output = false
            vim.g.molten_image_provider = "image.nvim"
            vim.g.molten_enter_output_behavior = "open_then_enter"
        end,
    },
    {
        -- see the image.nvim readme for more information about configuring this plugin
        "3rd/image.nvim",
        commit = "16f5407",
        opts = {
            backend = "kitty", -- whatever backend you would like to use
            -- max_width = 100,
            -- max_height = 16,
            max_height_window_percentage = 100,
            max_width_window_percentage = 100,
            window_overlap_clear_enabled = true, -- toggles images when windows are overlapped
            window_overlap_clear_ft_ignore = { "cmp_menu", "cmp_docs", "" },
        },
    }
},
```

</details>
