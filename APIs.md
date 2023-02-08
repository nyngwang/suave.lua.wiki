

## project JSON[@174287c](https://github.com/nyngwang/suave.lua/tree/174287c793c6f9df0f0c2ede0b929032a2342690)

This is an example to access the project JSON data and write it back:

```lua
local J = require('suave.utils.json')

-- read the data.
local succeeded, data = unpack(J.read_from_project_json())

if succeeded then
  -- do your stuff with the data.
  ...
end

-- write the data back.
J.write_to_project_json(data)
```