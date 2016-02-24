The submenu control offers a way to structure your settings by hiding parts of them in a folding sub panel.  
Initially it will only show the name and when clicked it will open and reveal all the controls that have been attached.  
While LAM does not prevent you from putting submenus into submenus, nested submenus are not supported yet and it will cause unexpected behavior.  

![A sample submenu control](images/submenu-control.jpg)  

##Data Table
|  property |       type       | optional |                            description                           |
|:----------|:-----------------|:---------|:-----------------------------------------------------------------|
| type      | string           | no       | The widget type of this control                                  |
| name      | string           | no       | The text to display for the submenu                              |
| controls  | table            | no       | This table contains all controls that are located in the submenu |
| tooltip   | string, function | yes      | The tooltip to display for the submenu                           |
| reference | string           | yes      | A unique global reference to the control                         |

##Exposed Methods
###control:UpdateValue()
This method updates the name and tooltip of the submenu with changes to the data table.

##Examples
```lua
LAM:RegisterOptionControls(panelName, {
	{
		type = "submenu",
		name = "My Submenu",
		tooltip = "My Submenu Tooltip",
		controls = {sliderData, buttonData},
		reference = "MyAddonSubmenu"
	}
})
```

```lua
local controls, submenuControls = {}, {}
controls[#controls + 1] = {
	type = "submenu",
	name = "My Other Submenu",
	controls = submenuControls
}
submenuControls[#submenuControls + 1] = sliderData
submenuControls[#submenuControls + 1] = buttonData
LAM:RegisterOptionControls(panelName, controls)
```