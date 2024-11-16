# Oil.nvim

Use this recipe to integrate with [oil.nvim](https://github.com/stevearc/oil.nvim).

Lazy.nvim config
```lua
{
  'stevearc/oil.nvim',
   opts = {
     keymaps = {
      ['<C-c>'] = 'actions.close',
      ['q'] = 'actions.close',
      ['gi'] = {
        desc = 'Open in Fugit2',
        callback = function()
          local oil = require("oil")
          local dir = oil.get_current_dir()
          if dir then
            oil.close()
            vim.cmd("Fugit2 " .. dir)
          end
        end
      }
    }
  },
  dependencies = { 'nvim-tree/nvim-web-devicons' },
  keys = {
    { '-', mode = 'n', '<cmd>Oil --float<cr>' }
  }
}
```

or setup

```lua
require("oil").setup({
  keymaps = {
    ['<C-c>'] = 'actions.close',
    ['q'] = 'actions.close',
    ['gi'] = {
      desc = 'Open in Fugit2',
      callback = function()
        local oil = require("oil")
        local dir = oil.get_current_dir()
        if dir then
          oil.close()
          vim.cmd("Fugit2 " .. dir)
        end
      end
    }
  }
})
```