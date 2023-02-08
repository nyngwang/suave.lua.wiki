**NOTICE**:

- You should always check for the latest README/docs before referencing the example code provided below.
- I have added the commit hash (at the time I'm writing this) for each plugin. Remember to update the commit hash in future updates.


## Work with `nanozuki/tabby.nvim`[@9065c65](https://github.com/nanozuki/tabby.nvim/tree/9065c65138b59ea8182024216a5bbcf0d77baebb)

You can restore those tabpage names, which are generated/specified in the following ways, for `nanozuki/tabby.nvim`:

- The `tab_name.name_fallback` function: https://github.com/nanozuki/tabby.nvim#line-option.
- The command `TabRename`: https://github.com/nanozuki/tabby.nvim#tab_name.

To list all the tabpage names, you can write something like this:

```lua
for tabnr, tabh in pairs(vim.api.nvim_list_tabpages()) do
  local tabname = require('tabby.feature.tab_name').get_raw(tabh)
  -- process the tab name...
end
```

Thus, your `suave.setup` will look like this: [@174287c](https://github.com/nyngwang/suave.lua/tree/174287c793c6f9df0f0c2ede0b929032a2342690)

```lua
suave.setup {
  store_hooks = {
    after_mksession = {
      function (data)
        -- always reset.
        data.tabby = {}
        for tabnr, tabh in pairs(vim.api.nvim_list_tabpages()) do
          data.tabby[tabnr] = require('tabby.feature.tab_name').get_raw(tabh)
        end
      end,
    },
  },
  restore_hooks = {
    after_source = {
      function (data)
        if not data or not data.tabby
        then return end

        for tabnr, tabh in pairs(vim.api.nvim_list_tabpages()) do
          if data.tabby[tabnr] then
            require('tabby.feature.tab_name').set(tabh, data.tabby[tabnr])
          end
        end
      end,
    },
  },
}
```


