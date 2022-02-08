Below you will find each control type provided by LibAddonMenu-2.0, and the detailed docs for each field in their data tables.

### PANEL

* **type** = "panel",
* **name** = "Window Title", -- or string id or function returning a string
* **displayName** = "My Longer Window Title",  -- or string id or function returning a string (optional) (can be useful for long addon names or if you want to colorize it)
* **author** = "Seerah",  -- or string id or function returning a string (optional)
* **version** = "2.0",  -- or string id or function returning a string (optional)
* **website** = "http://www.esoui.com/downloads/info7-LibAddonMenu.html", -- URL of website where the addon can be updated or function (optional)
* **feedback** = "https://www.esoui.com/portal.php?uid=5815", -- URL of website where feedback/feature requests/bugs can be reported for the addon or function (optional)
* **translation** = "https://www.esoui.com/portal.php?uid=5815", -- URL of website where translation texts of the addon can be helped with or function (optional)
* **donation** = "http://www.esoui.com/downloads/info7-LibAddonMenu.html", -- URL of website where a donation for the addon author can be raised or function (optional)
* **keywords** = "settings", -- additional keywords for search filter (it looks for matches in name..keywords..author) (optional)
* **slashCommand** = "/myaddon", -- will register a keybind to open to this panel (don't forget to include the slash!) (optional)
* **registerForRefresh** = true, --boolean (optional) (will refresh all options controls when a setting is changed and when the panel is shown)
* **registerForDefaults** = true, --boolean (optional) (will set all options controls back to default values)
* **resetFunc** = function() print("defaults reset") end, --(optional) custom function to run after settings are reset to defaults

### BUTTON

* **type** = "button",
* **name** = "My Button", -- string id or function returning a string
* **func** = function() end,
* **tooltip** = "Button's tooltip text.", -- string id or function returning a string (optional)
* **width** = "full", --or "half" (optional)
* **disabled** = function() return db.someBooleanSetting end, --or boolean (optional)
* **icon** = "icon\\path.dds", --(optional)
* **isDangerous** = false, -- boolean, if set to true, the button text will be red and a confirmation dialog with the button label and warning text will show on click before the callback is executed (optional)
* **warning** = "Will need to reload the UI.", --(optional)
* **reference** = "MyAddonButton", -- unique global reference to control (optional)
* **helpUrl** = "https://www.esoui.com/portal.php?id=218&a=faq", -- a string URL or a function that returns the string URL (optional)

### CHECKBOX

* **type** = "checkbox",
* **name** = "My Checkbox", -- or string id or function returning a string
* **getFunc** = function() return db.var end,
* **setFunc** = function(value) db.var = value doStuff() end,
* **tooltip** = "Checkbox's tooltip text.", -- or string id or function returning a string (optional)
* **width** = "full", -- or "half" (optional)
* **disabled** = function() return db.someBooleanSetting end, --or boolean (optional)
* **warning** = "May cause permanent awesomeness.", -- or string id or function returning a string (optional)
* **requiresReload** = false, -- boolean, if set to true, the warning text will contain a notice that changes are only applied after an UI reload and any change to the value will make the "Apply Settings" button appear on the panel which will reload the UI when pressed (optional)
* **default** = defaults.var, -- a boolean or function that returns a boolean (optional)
* **reference** = "MyAddonCheckbox", -- unique global reference to control (optional)
* **helpUrl** = "https://www.esoui.com/portal.php?id=218&a=faq", -- a string URL or a function that returns the string URL (optional)

### COLORPICKER

* **type** = "colorpicker",
* **name** = "My Color Picker", -- or string id or function returning a string
* **getFunc** = function() return db.r, db.g, db.b, db.a end, --(alpha is optional)
* **setFunc** = function(r,g,b,a) db.r=r, db.g=g, db.b=b, db.a=a end, --(alpha is optional)
* **tooltip** = "Color Picker's tooltip text.", -- or string id or function returning a string (optional)
* **width** = "full", --or "half" (optional)
* **disabled** = function() return db.someBooleanSetting end, --or boolean (optional)
* **warning** = "May cause permanent awesomeness.", -- or string id or function returning a string (optional)
* **requiresReload** = false, -- boolean, if set to true, the warning text will contain a notice that changes are only applied after an UI reload and any change to the value will make the "Apply Settings" button appear on the panel which will reload the UI when pressed (optional)
* **default** = {r = defaults.r, g = defaults.g, b = defaults.b, a = defaults.a}, --(optional) table of default color values (or default = defaultColor, where defaultColor is a table with keys of r, g, b[, a]) or a function that returns the color
* **reference** = "MyAddonColorpicker" -- unique global reference to control (optional)
* **helpUrl** = "https://www.esoui.com/portal.php?id=218&a=faq", -- a string URL or a function that returns the string URL (optional)

### CUSTOM
This control serves as a container for your custom created content. It has dimension constraints set on it which allow it to have a max height of 100.

* **type** = "custom",
* **reference** = "MyAddonCustomControl", --(optional) unique name for your control to use as reference
* **refreshFunc** = function(customControl) end, --(optional) function to call when panel/controls refresh
* **width** = "full", --or "half" (optional)
* **helpUrl** = "https://www.esoui.com/portal.php?id=218&a=faq", -- a string URL or a function that returns the string URL (optional)

### DESCRIPTION

* **type** = "description",
* **text** = "My description text to display.", -- or string id or function returning a string
* **title** = "My Title", -- or string id or function returning a string (optional)
* **width** = "full", --or "half" (optional)
* **disabled** = function() return db.someBooleanSetting end, --or boolean (optional)
* **reference** = "MyAddonDescription" -- unique global reference to control (optional)
* **helpUrl** = "https://www.esoui.com/portal.php?id=218&a=faq", -- a string URL or a function that returns the string URL (optional)

### DIVIDER
* **type** = "divider",
* **width** = "full", --or "half" (optional)
* **height** = 10, (optional)
* **alpha** = 0.25, (optional)
* **reference** = "MyAddonDivider" -- unique global reference to control (optional)
* **helpUrl** = "https://www.esoui.com/portal.php?id=218&a=faq", -- a string URL or a function that returns the string URL (optional)

### DROPDOWN

* **type =** "dropdown",
* **name =** "My Dropdown", -- or string id or function returning a string
* **choices** = {"table", "of", "choices"},
* **choicesValues** = {"foo", 2, "three"}, -- if specified, these values will get passed to setFunc instead (optional)
* **getFunc** = function() return db.var end,
* **setFunc** = function(var) db.var = var doStuff() end,
* **tooltip** = "Dropdown's tooltip text.", -- or string id or function returning a string (optional)
* **choicesTooltips** = {"tooltip 1", "tooltip 2", "tooltip 3"}, -- or array of string ids or array of functions returning a string (optional)
* **sort =** "name-up", --or "name-down", "numeric-up", "numeric-down", "value-up", "value-down", "numericvalue-up", "numericvalue-down" (optional) - if not provided, list will not be sorted
* **width =** "full", --or "half" (optional)
* **scrollable** = true, -- boolean or number, if set the dropdown will feature a scroll bar if there are a large amount of choices and limit the visible lines to the specified number or 10 if true is used (optional)
* **disabled** = function() return db.someBooleanSetting end, --or boolean (optional)
* **warning** = "May cause permanent awesomeness.", -- or string id or function returning a string (optional)
* **requiresReload** = false, -- boolean, if set to true, the warning text will contain a notice that changes are only applied after an UI reload and any change to the value will make the "Apply Settings" button appear on the panel which will reload the UI when pressed (optional)
* **default** = defaults.var, -- default value or function that returns the default value (optional)
* **reference** = "MyAddonDropdown" -- unique global reference to control (optional)
* **helpUrl** = "https://www.esoui.com/portal.php?id=218&a=faq", -- a string URL or a function that returns the string URL (optional)

### EDITBOX

* **type** = "editbox",
* **name** = "My Editbox", -- or string id or function returning a string
* **getFunc** = function() return db.text end,
* **setFunc** = function(text) db.text = text doStuff() end,
* **tooltip** = "Editbox's tooltip text.", -- or string id or function returning a string (optional)
* **isMultiline** = true, --boolean (optional)
* **isExtraWide** = true, --boolean (optional)
* **width** = "full", --or "half" (optional)
* **disabled** = function() return db.someBooleanSetting end, --or boolean (optional)
* **warning** = "May cause permanent awesomeness.", -- or string id or function returning a string (optional)
* **requiresReload** = false, -- boolean, if set to true, the warning text will contain a notice that changes are only applied after an UI reload and any change to the value will make the "Apply Settings" button appear on the panel which will reload the UI when pressed (optional)
* **default** = defaults.text, -- default value or function that returns the default value (optional)
* **reference** = "MyAddonEditbox" -- unique global reference to control (optional)
* **helpUrl** = "https://www.esoui.com/portal.php?id=218&a=faq", -- a string URL or a function that returns the string URL (optional)

### HEADER
Displays a header with a divider above the text.

* **type** = "header",
* **name** = "My Header", -- or string id or function returning a string
* **width** = "full", --or "half" (optional)
* **reference** = "MyAddonHeader" -- unique global reference to control (optional)
* **helpUrl** = "https://www.esoui.com/portal.php?id=218&a=faq", -- a string URL or a function that returns the string URL (optional)

### ICONPICKER

* **type** = "iconpicker",
* **name** = "My Icon Picker", -- or string id or function returning a string
* **choices** = {"texture path 1", "texture path 2", "texture path 3"},
* **getFunc** = function() return db.var end,
* **setFunc** = function(var) db.var = var doStuff() end,
* **tooltip** = "Color Picker's tooltip text.", -- or string id or function returning a string (optional)
* **choicesTooltips** = {"icon tooltip 1", "icon tooltip 2", "icon tooltip 3"}, -- or array of string ids or array of functions returning a string (optional)
* **maxColumns** = 5, -- number of icons in one row (optional)
* **visibleRows** = 4.5, -- number of visible rows (optional)
* **iconSize** = 28, -- size of the icons (optional)
* **defaultColor** = ZO_ColorDef:New("FFFFFF"), -- default color of the icons (optional)
* **width** = "full", --or "half" (optional)
* **beforeShow** = function(control, iconPicker) return preventShow end, --(optional)
* **disabled** = function() return db.someBooleanSetting end, --or boolean (optional)
* **warning** = "May cause permanent awesomeness.", -- or string id or function returning a string (optional)
* **requiresReload** = false, -- boolean, if set to true, the warning text will contain a notice that changes are only applied after an UI reload and any change to the value will make the "Apply Settings" button appear on the panel which will reload the UI when pressed (optional)
* **default** = defaults.var, -- default value or function that returns the default value (optional)
* **reference** = "MyAddonIconPicker" -- unique global reference to control (optional)
* **helpUrl** = "https://www.esoui.com/portal.php?id=218&a=faq", -- a string URL or a function that returns the string URL (optional)

### SLIDER

* **type** = "slider",
* **name** = "My Slider", -- or string id or function returning a string
* **getFunc** = function() return db.var end,
* **setFunc** = function(value) db.var = value doStuff() end,
* **min** = 0,
* **max** = 20,
* **step** = 1, --(optional)
* **clampInput** = true, -- boolean, if set to false the input won't clamp to min and max and allow any number instead (optional)
* **clampFunction** = function(value, min, max) return math.max(math.min(value, max), min) end, -- function that is called to clamp the value (optional)
* **decimals** = 0, -- when specified the input value is rounded to the specified number of decimals (optional)
* **autoSelect** = false, -- boolean, automatically select everything in the text input field when it gains focus (optional)
* **inputLocation** = "below", -- or "right", determines where the input field is shown. This should not be used within the addon menu and is for custom sliders (optional) 
* **tooltip** = "Slider's tooltip text.", -- or string id or function returning a string (optional)
* **width** = "full", --or "half" (optional)
* **disabled** = function() return db.someBooleanSetting end, --or boolean (optional)
* **warning** = "May cause permanent awesomeness.", -- or string id or function returning a string (optional)
* **requiresReload** = false, -- boolean, if set to true, the warning text will contain a notice that changes are only applied after an UI reload and any change to the value will make the "Apply Settings" button appear on the panel which will reload the UI when pressed (optional)
* **default** = defaults.var, -- default value or function that returns the default value (optional)
* **reference** = "MyAddonSlider" -- unique global reference to control (optional)
* **helpUrl** = "https://www.esoui.com/portal.php?id=218&a=faq", -- a string URL or a function that returns the string URL (optional)

### SUBMENU
Creates a collapsible submenu to hold other controls. These controls should have their data tables stored in the submenu's "controls" field, rather in the main group with the controls in the main display. Indexing of the controls table can begin at 1. This is the only control that cannot have its width changed.

* **type** = "submenu",
* **name** = "Submenu Title", -- or string id or function returning a string
* **icon** = "path/to/my/icon.dds", -- or function returning a string (optional)
* **iconTextureCoords** = {left, right, top, bottom}, -- or function returning a table (optional)
* **tooltip** = "My submenu tooltip", -- -- or string id or function returning a string (optional)
* **controls** = {sliderData, buttonData} --(optional) used by LAM
* **disabled** = function() return db.someBooleanSetting end, --or boolean (optional)
* **disabledLabel** = function() return db.someBooleanSetting end, --or boolean (optional)
* **reference** = "MyAddonSubmenu" --(optional) unique global reference to control
* **helpUrl** = "https://www.esoui.com/portal.php?id=218&a=faq", -- a string URL or a function that returns the string URL (optional)

### TEXTURE

* **type** = "texture",
* **image** = "file/path.dds",
* **imageWidth** = 64, --max of 250 for half width, 510 for full
* **imageHeight** = 32, --max of 100
* **tooltip** = "Image's tooltip text.", -- or string id or function returning a string (optional)
* **width** = "full", --or "half" (optional)
* **reference** = "MyAddonTexture" --(optional) unique global reference to control
* **helpUrl** = "https://www.esoui.com/portal.php?id=218&a=faq", -- a string URL or a function that returns the string URL (optional)
