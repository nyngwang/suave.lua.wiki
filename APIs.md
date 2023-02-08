

## project JSON

This is an example to access the project JSON data and write it back:

```lua
local J = require('suave.utils.json')


local project_data = J.read_from_project_json() -- read the data.

-- do your stuff with the data.

J.write_to_project_json(project_data) -- write the data back.
```