## Data Table
|  property      |       type               | default | required |                            description                                                  |
|:---------------|:-------------------------|:--------|:---------|:----------------------------------------------------------------------------------------|
| type           | string                   | -       | yes      | The widget type of this control ("custom")                          |
| reference      | string                   | -       | no       | "MyAddonCustomControl", unique name for your control to use as reference |
| createFunc     | function                 | -       | no       | function (customControl) end, function to call when this custom control was created 
| refreshFunc    | function                 | -       | no       | function(customControl) end, function to call when panel/controls refresh                             |
| minHeight      | number                   | 26      | no       | "full" or "half" width in the panel                                                     | maxHeight      | number                   | 4 * minHeight | no | "full" or "half" width in the panel                                                     | width          | string                   | "full"  | no       | "full" or "half" width in the panel                                                     |

## Example
```lua
{
  type = "custom",
  reference = "MyAddonCustomControl", -- unique name for your control to use as reference
  refreshFunc = function(customControl) end, --(optional) function to call when panel/controls refresh
  width = "half",	--or "half" (optional)
},
```