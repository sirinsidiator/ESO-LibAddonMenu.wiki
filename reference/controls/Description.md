The description control can be used to add a text block to your settings panel.  

![A sample description control](../../images/description-control.jpg)  

##Data Table
|  property |       type       | optional |                            description                           |
|:----------|:-----------------|:---------|:-----------------------------------------------------------------|
| type      | string           | no       | The widget type of this control                                  |
| text      | string           | no       | The description text to display                                  |
| title     | string           | yes      | A title for the description block                                |
| width     | string           | yes      | "full" or "half" width in the panel                              |
| reference | string           | yes      | A unique global reference to the control                         |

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