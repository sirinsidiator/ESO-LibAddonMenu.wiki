The texture control can be used to add an image to your settings panel.  
When you create your own images, keep in mind that their size has to be a power of 2 and the file has to exist before you launch the game.

![A sample texture control](../../images/texture-control.jpg)  

##Data Table
|  property   |       type       | optional |                            description                                        |
|:------------|:-----------------|:---------|:------------------------------------------------------------------------------|
| type        | string           | no       | The widget type of this control                                               |
| image       | string           | no       | The path to the image file to display                                         |
| imageWidth  | string           | no       | The display width of the image. Max of 250 for half and 510 for full width    |
| imageHeight | string           | no       | The display height of the image. Max of 100                                   |
| tooltip     | string           | yes      | The tooltip to display for the image                                          |
| width       | string           | yes      | "full" or "half" width in the panel                                           |
| reference   | string           | yes      | A unique global reference to the control                                      |

##Exposed Methods
_- none -_

##Examples
```lua
LAM:RegisterOptionControls(panelName, {
	{
		type = "texture",
		image = "MyAddon/images/MyCustomSeparator.dds",
		imageWidth = "510",
		imageHeight = "20"
	}
})
```