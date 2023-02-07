
## Work with `nanozuki/tabby.nvim`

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

Thus, your `suave.setup` will look like this:

```lua
suave.setup {
  store_hooks = {
    after_mksession = {
      function (data)
        -- always reset.
        data.tabby = {}
        for tabnr, tabh in pairs(vim.api.nvim_list_tabpages()) do
          data.tabby[tostring(tabnr)] = require('tabby.feature.tab_name').get_raw(tabh)
        end
      end,
    },
  },
-- more lines omitted...
```


