## A Beginner’s Guide

### Include LAM2 into your addon
You may either embed the library and LibStub in your addon and load the files from your addon manifest, or have the library installed like any other normal addon.

If your addon embeds the library, you may place this line in your manifest file, just in case the user also has a standalone version installed.
```
## OptionalDependsOn: LibAddonMenu-2.0
```

If you are depending on the library being installed separately and are not embedding it, then you must include this line in your text file.
```
## DependsOn: LibAddonMenu-2.0
```

Either way you choose, LibStub will ensure that only one copy of the library (the newest revision) is loaded into memory.

When embedding the libary, remove the internal LibAddonMenu-2.0 folder from the main library download.  I usually place my libraries in a sub-folder called "libs", but you may put them wherever you like in your addon directory.  This is how I would then list the files in my manifest.  (LAM2's widget controls are broken out into their own files to keep their code clean - this is why there is so many.  Good thing you only have to copy-paste this once!)

```
libs\LibAddonMenu-2.0\LibAddonMenu-2.0.lua
libs\LibAddonMenu-2.0\controls\panel.lua
libs\LibAddonMenu-2.0\controls\submenu.lua
libs\LibAddonMenu-2.0\controls\button.lua
libs\LibAddonMenu-2.0\controls\checkbox.lua
libs\LibAddonMenu-2.0\controls\colorpicker.lua
libs\LibAddonMenu-2.0\controls\iconpicker.lua
libs\LibAddonMenu-2.0\controls\custom.lua
libs\LibAddonMenu-2.0\controls\description.lua
libs\LibAddonMenu-2.0\controls\dropdown.lua
libs\LibAddonMenu-2.0\controls\editbox.lua
libs\LibAddonMenu-2.0\controls\header.lua
libs\LibAddonMenu-2.0\controls\slider.lua
libs\LibAddonMenu-2.0\controls\texture.lua
libs\LibAddonMenu-2.0\controls\divider.lua
```
(Don't forget to also embed LibStub and have it listed to load prior to LibAddonMenu!)


### Getting the library from LibStub
```lua
local LAM = LibStub:GetLibrary("LibAddonMenu-2.0")
--OR--
local LAM = LibStub("LibAddonMenu-2.0")
--returns a reference to the library table
```

### Creating your own settings dialog
First, you will need to create a table for your panel data and another table for your options data. (These two tables may be contained in another table, however the two tables must be separate from each other when passed to LAM2.)

At the top of panel.lua (found in LibAddonMenu-2.0\controls) you will find what keys (fields) must be found in your table, what fields are optional, and what type of data may be assigned to them. Feel free to store more data in your table that you will require for your addon. This table will be stored to the panel object created for your addon in the “data” field.

Example using only the required fields:
```lua
    local panelData = {
         type = "panel",
         name = "My Addon",
    }
```

Then register your addon with LAM2 along with this table. The first arg passed to the function is a unique reference to your addon panel - this will be used as the panel’s global name, so be specific. (As always, grab the copy of the library through LibStub first.)

```lua
    local LAM2 = LibStub("LibAddonMenu-2.0")
    LAM2:RegisterAddonPanel("MyAddonOptions", panelData)
```

Like at the top of panel.lua, the file for each control contains each required and optional field that may be set in its data table. Again, additional data may be stored in the table if required, and may be found in the data table on the control object.

Below, you will find an example creating a checkbox, dropdown and slider control. The control data tables are stored in the main options data table in index-value pairs. The index is numerical, and is the order in which your controls will be created and arranged. The value assigned to each index is the table in which the control’s data is stored.

Example using only the required fields:
```lua
    local optionsData = {
         [1] = {
              type = "checkbox",
              name = "My Checkbox",
              tooltip = "Checkbox's tooltip text.",
              getFunc = function() return true end,
              setFunc = function(value) d(value) end,
         },
         [2] = {
              type = "dropdown",
              name = "My Dropdown",
              tooltip = "Dropdown's tooltip text.",
              choices = {"table", "of", "choices"},
              getFunc = function() return "of" end,
              setFunc = function(var) print(var) end,
         },
         [3] = {
              type = "slider",
              name = "My Slider",
              tooltip = "Slider's tooltip text.",
              min = 0,
              max = 20,
              getFunc = function() return 3 end,
              setFunc = function(value) d(value) end,
         },
    }
```

You can find examples for each control type, including how to nest controls within a submenu and its data table, in exampleoptions.lua.

Register your options to your addon panel using the same unique reference you assigned it in the previous function call to LAM2.
```lua
    LAM2:RegisterOptionControls("MyAddonOptions", optionsData)
```
