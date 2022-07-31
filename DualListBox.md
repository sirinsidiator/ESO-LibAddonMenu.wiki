## This widget is not included into LibAddonMenu and needs to be separately download from www.esoui.com:
https://www.esoui.com/downloads/info3434.html

**This widget needs the library LibShifterBox as depencency**: https://www.esoui.com/downloads/info2444-LibShifterBox.html
LibShifterBox API and callbacks: https://github.com/klingo/ESO-LibShifterBox#api-reference

![DualListBox example image](https://cdn-eso.mmoui.com/preview/pvw11741.png)

## Possibilities:
1. Button to move all selected entries to the right
1. Button to move all selected entries to the left
1. Button to move all entries to the right
1. Button to move all entries to the left
1. Drag drop selected entries(left/right)
1. Sort left / right list with a header button
1. Callbacks upon move, highlight, mouseOver of entries, according to documnetation of LibShifterBox

## Data Table
|  property           |  type                    | default | required |                            description                                             |
|:--------------------|:-------------------------|:--------|:---------|:-----------------------------------------------------------------------------------|
| type                | string                   | -       | yes      | The widget type of this control ("duallistbox")                                         |
| name                | string                   | -       | yes      | My DualListBox", string id or function returning a string                              |
| tooltip             | number, string, function | nil     | no       | "OrderListBox's tooltip text.", or string id or function returning a string                 |
| reference      | string                   | nil     | no       | A unique global reference to the control 
| width               | string                   | "full"  | no       | "full" or "half" width in the panel    |                                           
| minHeight      | number                   | 26      | no       | number for the minimum height of this control. Standard is (rowMinHeight = 25) multiplied by 5 
| maxHeight      | number                   | 4*minHeight     | no       | number for the maximum height of this control. Standard is (minHeight) 
| getFuncLeftList| function                 | -       | yes      | function() return db.leftListTable, -- returning a table of the left list entries. The table returned MUST BE CHANGABLE via this pointer!
| getFuncRightList| function                | -       | yes      | function() return db.rightListTable, -- returning a table of the right list entries. The table returned MUST BE CHANGABLE via this pointer!
| setFuncLeftList| function                 | -       | yes      | function(listEntries) db.leftListTable = listEntries end -- Saving a table for the left list entries, where table uses a unique number (accross left & right list!) key and a String as value,
| setFuncRightList| function                | -       | yes      | function(listEntries) db.rightListTable= listEntries  -- Saving a table for the right list entries, where table uses a unique number (accross left & right list!) key and a String as value,
| defaultLeftList| table                    | -       | yes      | { [1] = "Test", [2] = "Test2" } --table or function returning a table with the default entries at the left list (optional). Left and right list's keys must be unique in total!
| defaultRightList| table                   | -       | yes      | { [3] = "Value1", [4] = "Value2" } --table or function returning a table with the default entries at the right list (optional). Left and right list's keys must be unique in total!
| resetFunc | function                 | -       | no  | function(customControl) our code to reset the 2 listBoxes now. customControl.dualListBox provides functions ClearLeftList(), ClearRightList(), AddEntriesToLeftList(listEntries), AddEntriesToRightList(listEntries)  end (optional),
|
|
|
| rowHeight      | number                   | 25      | no       | function() return db.rowHeightNumber end, --or number for the height of the row of the entries in listEntries. Default: 25 (optional) |
| rowTemplate      | String | "LAM2_Orderlistbox_<br>Widget_Scrolllist_Row" | no       | String or function returning String defining the XML virtual template control for a row of the listEntries (optional)
| rowFont      | String | "ZoFontWinH4"      | no       |  String or function returning a String of the font to use for the row (optional),
| rowMaxLineCount      | number                   | 1 | no       |  Number or function returning a number of the maximum text lines within the row. 1 = Only 1 text line, no wrapping, get's truncated. (optional)
| rowSelectionTemplate      | String | "ZO_ThinListHighlight"      | no       | String or function returning a String defining the XML virtual template control for the selection at a row of the listEntries (optional)
| rowSelectedCallback      | function | nil | no | function doStuffOnSelection(rowControl, previouslySelectedData, selectedData, reselectingDuringRebuild) end, An optional callback function when a row of the listEntries got selected. The standard selection callback function, adding the selection XML template, will always run BEFORE this optional one (optional)
| rowHideCallback      | function | nil | no       |  function doStuffOnHide(rowControl, currentRowData) end, An optional callback function when a row of the listEntries got hidden (optional)
| dataTypeSelectSound      | String | "NONE" | no | String or function returning a String of a sound from the global SOUNDS table. Will be played as any row containing the datatype (1) of the orderListBox will be selected (optional)
| dataTypeResetControlCallback      | function | nil | no       |  function doStuffOnReset(control) end, An optional callback function when the datatype control gets reset. (optional)
| disableDrag    | boolean, function        | false   | no       | boolean or function returning a boolean (optional). Disable the drag&drop of the rows
| disableButtons | boolean, function        | false   | no       | function returning a boolean (optional). Disable the move up/move down/move to top/move to bottom buttons
| showPosition   | boolean, function        | false   | no       | or function returning a boolean (optional). Show the position number in front of the list entry
| showValue | boolean, function        | false   | no       | or function returning a boolean (optional). Show the value of the entry after the list entry text, surrounded by []
| showValueAtTooltip | boolean, function        | false   | no       | or function returning a boolean (optional). Show the value of the entry after the tooltip text, surrounded by []
| disabled            | boolean, function        | false   | no       | Determines if the order listbox is disabled and its value cannot be changed               | warning             | number, string, function | nil     | no       | Shows a warning icon beside the button which has a tooltip with some warning text  
| requiresReload | boolean                  | false   | no       | Appends a special warning text and shows a reload button if the value is changed        
| default        | number, function         | nil     | no       | listEntries = defaults.listEntries , table of default date values (or default = defaultEntries, where defaultEntries is a table with the list entries) or a function that returns the list entries

## Examples
```lua

--SavedVariables example: Defaults
local defaults = {
    --Attention: Left and right list MUST have unique keys in combination: Means same key cannot be in both tables!
    --If you use resetFunc at the widget to clear the left list and right list manually make sure to always clear both tables
    --before trying to add new entries! Else the keys might still be in rightList as you try to add default keys (with same key) in leftList e.g.
   leftList = { [1] = "Test 1", [2] = "Test 2" },
   rightList = { [3] = "Test 3", [4] = "Test 4"}
}
--SavedVariables example: SV table
local settings = ZO_SavedVars:NewAccountWide(MyAddonSVTableName, 1, "settingsForAll", defaults, GetWorldName())


--settings.testLeftList = {} --If SavedVariables are empty: should be filled from defaults SV "defaults" via entry defaultLeftList 
--settings.testRightList = {} --If SavedVariables are empty: should be filled from defaults SV "defaults" via entry defaultRightList


--For the LAM optionsData at you panel's data
{
            type        = "duallistbox",
            name        = "MyAddonCustomControlName",
            reference   = "MyAddonCustomControl", -- unique name for your control to use as reference (optional) The <reference>.dualListBox is the direct reference to the dual list box control then
            refreshFunc = function(customControl) end, -- function to call when panel/controls refresh (optional)
            width       = "full", -- or "half" (optional)
            minHeight   = function() return 26 end, --or number for the minimum height of this control. Default: 26 (optional)
            maxHeight   = function() return 300 end, --or number for the maximum height of this control. Default: 4 * minHeight (optional)

            getFuncLeftList = function() return settings.testLeftList end,
            setFuncLeftList = function(values) settings.testLeftList = values end,
            getFuncRightList = function() return settings.testRightList end,
            setFuncRightList = function(values) settings.testRightList = values end,
            defaultLeftList =  defaults.leftList, --table or function returning a table with the default entries at the left list (optional). Left and right list's keys must be unique in total!
            defaultRightList = defaults.leftList, --table or function returning a table with the default entries at the right list (optional). Left and right list's keys must be unique in total!
            resetFunc = function(customControl) your code to reset the 2 listBoxes now. customControl.dualListBox provides functions ClearLeftList(), ClearRightList(), AddEntriesToLeftList(listEntries), AddEntriesToRightList(listEntries)  end, (optional)
            --======================================================================================================================
            -- -v- The dual lists setup data                                                                                -v-
            --======================================================================================================================
            setupData   = {
                --The overall dual list box control setup data
                name                 = "LAM_DUALLISTBOX_EXAMPLE1",
                width                = 580, --number of function returning a number for the width of both list boxes together
                height               = 200, --number of function returning a number for the height of both list boxes together. minHeight of the LAM control needs to be >= this value!
                --======================================================================================================================
                ----  -v- The custom settings for the dual lists                                                            -v-
                --======================================================================================================================
                --The setup data for the lists
                -->The custom settings are defined via the library LibShifterBox. You can find the documentation here:
                -->https://github.com/klingo/ESO-LibShifterBox#api-reference    Search for "customSettings"
                customSettings       = {
                    enabled            = true, -- boolean value or function returning a boolean to tell if the dual list box widget is enabled (default = true)? (optional)
                    showMoveAllButtons = true, -- the >> and << buttons to move all entries can be hidden if set to false (default = true). (optional)
                    dragDropEnabled    = true, -- entries can be moved between lsit with drag-and-drop (default = true). (optional)
                    sortEnabled        = true, -- sorting of the entries can be disabled (default = true). (optional)
                    sortBy             = "value", -- sort the list by value or key (allowed are: "value" or "key")  (default = "value"). (optional)
                    disabled = function()
                        FCOUS.disabledLSB = FCOUS.disabledLSB or false
                        return FCOUS.disabledLSB
                    end,

                    --======================================================================================================================
                    leftList           = {                -- list-specific settings that apply to the LEFT list
                        title                          = "Title left", -- the title/header of the list (default = ""). (optional)
                        rowHeight                      = 32, -- the height of an individual row/entry (default = 32). (optional)
                        rowTemplateName                = "ShifterBoxEntryTemplate", -- an individual XML (cirtual) control can be provided for the rows/entries (default = "ShifterBoxEntryTemplate"). (optional)
                        emptyListText                  = GetString(LIBSHIFTERBOX_EMPTY), -- the text to be displayed if there are no entries left in the list (default = GetString(LIBSHIFTERBOX_EMPTY)). (optional)
                        fontSize                       = 18, -- size of the font (default = 18). (optional)
                        --[[
                        rowDataTypeSelectSound         = "ABILITY_SLOTTED", -- an optional sound to play when a row of this data type is selected (default = "ABILITY_SLOTTED"). (optional)
                        rowOnMouseRightClick           = function(rowControl, data)
                            -- an optional callback function when a right-click is done inside a row element (e.g. for custom context menus) (optional)
                            d("LSB: left OnMouseRightClick: " .. tostring(data.tooltipText))   -- reading custom 'tooltipText' from 'rowSetupAdditionalDataCallback'
                        end,
                        rowSetupCallback               = function(rowControl, data)
                            -- function that will be called when a control of this type becomes visible (optional)
                            d("LSB: left RowSetupCallback")                      -- Calls self:SetupRowEntry, then this function, finally ZO_SortFilterList.SetupRow
                        end,
                        rowSetupAdditionalDataCallback = function(rowControl, data)
                            -- an optional function to extended data table of the row with additional data during the 'rowSetupCallback' (optional)
                            d("LSB: left SetupAdditionalDataCallback")
                            data.tooltipText = data.value
                            return rowControl, data                         -- this callback function must return the rowControl and (enriched) data again
                        end,
                        rowResetControlCallback        = function()
                            -- an optional callback function when the datatype control gets reset (optional)
                            d("LSB: left RowResetControlCallback")
                        end,
                        ]]
                    },

                    --======================================================================================================================
                    rightList          = {               -- list-specific settings that apply to the RIGHT list
                        title                          = "Title right",
                        --rowHeight = 32,
                        --rowTemplateName = "ShifterBoxEntryTemplate",
                        --emptyListText = GetString(LIBSHIFTERBOX_EMPTY),
                        --fontSize = 18,
                        --rowDataTypeSelectSound = "ABILITY_SLOTTED",
                        --[[
                        rowOnMouseRightClick           = function(rowControl, data)
                            -- an optional callback function when a right-click is done inside a row element (e.g. for custom context menus) (optional)
                            d("LSB: right OnMouseRightClick: " .. tostring(data.tooltipText))   -- reading custom 'tooltipText' from 'rowSetupAdditionalDataCallback'
                        end,
                        rowSetupCallback               = function(rowControl, data)
                            -- function that will be called when a control of this type becomes visible (optional)
                            d("LSB: right RowSetupCallback")                      -- Calls self:SetupRowEntry, then this function, finally ZO_SortFilterList.SetupRow
                        end,
                        rowSetupAdditionalDataCallback = function(rowControl, data)
                            -- an optional function to extended data table of the row with additional data during the 'rowSetupCallback' (optional)
                            d("LSB: right SetupAdditionalDataCallback")
                            data.tooltipText = data.value
                            return rowControl, data                         -- this callback function must return the rowControl and (enriched) data again
                        end,
                        rowResetControlCallback        = function()
                            -- an optional callback function when the datatype control gets reset (optional)
                            d("LSB: right RowResetControlCallback")
                        end,
                        ]]
                    },

                    --======================================================================================================================
                    --Callbacks that fire as a list is created, filled, cleared, entry is slected, unselected, row mouseOver, row mouseExit, dragDropStart, dragDropEnd, etc. happens
                    callbackRegister   = {                                    -- directly register callback functions with any of the exposed events
                        [LibShifterBox.EVENT_LEFT_LIST_ROW_ON_MOUSE_ENTER]  = function(rowControl, shifterBox, data)
                            d("LSB: LeftListRowOnMouseEnter")
                        end,
                        [LibShifterBox.EVENT_RIGHT_LIST_ROW_ON_MOUSE_ENTER] = function(rowControl, shifterBox, data)
                            d("LSB: RightListRowOnMouseEnter")
                        end,
                    }
                },

                --======================================================================================================================
                ----  -^- The custom settings for the dual lists                                                            -^-
                --======================================================================================================================
            }
},

```

## Known problems:
The LAM reset to defaults will start to work as LibAddonMenu-2.0 will integrate the needed changes to panel.lua, function ForceDefaults(panel):
Add new widegt.data.resetFunc support: https://github.com/sirinsidiator/ESO-LibAddonMenu/pull/130