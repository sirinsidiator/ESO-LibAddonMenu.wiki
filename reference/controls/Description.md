The description control can be used to add a text block to your settings panel.  

![A sample description control](images/description-control.jpg)  

##Data Table
|  property |       type               | required |                            description                           |
|:----------|:-------------------------|:---------|:-----------------------------------------------------------------|
| type      | string                   | yes      | The widget type of this control ("description")                  |
| text      | number, string, function | yes      | The description text to display                                  |
| title     | number, string, function | no       | A title for the description block                                |
| width     | string                   | no       | "full" or "half" width in the panel                              |
| reference | string                   | no       | A unique global reference to the control                         |

##Exposed Methods
###control:UpdateValue()
This method updates the title and text of the description with changes to the data table.

##Examples
```lua
LAM:RegisterOptionControls(panelName, {
	{
		type = "description",
		title = "My Description",
		text = [[My very informative description text that can span
multiple \nrows,
have |cff0000color tags|r and |t14:14:/EsoUI/Art/Help/help_tabIcon_tutorial_up.dds|t icons.]],
		reference = "MyAddonDescription"
	}
})

MyAddonDescription.data.title = "My New Description Title"
MyAddonDescription:UpdateValue()
```