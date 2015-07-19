# Unit frame addon integration
Current versions of BuffFilter come with built-in knowledge of the most popular unit frame addons, such as ForgeUI and PotatoUI.

For BuffFilter to integrate with these addons, detailed information about the addons' internal structure is required. Having this information hardcoded in BuffFilter means that any internal structure change in the addon must be reflected in BuffFilters configuration. Supporting new unit frame addons also requires BuffFilter changes/releases.

As per BuffFilter v6.0, it is possible for unit frame authors to integrate with BuffFilter, instead of just the other way around. This allows unit frame authors to refactor as they wish without breaking BuffFilter support.

## Short version
1. Have your addon register as event handler for the `BuffFilter_RegisterSupportedAddons` event.
1. As reaction to the event, call `BuffFilter:RegisterSupportedAddon(strAddonName, tAddonDetails)`. The `tAddonDetails` structure contains the required details for BuffFilter to scan/filter buffbars in your addon. 

See the example app below, it's pretty simple.

## Example application
This short example app shows how to replace the configuration for the stock Carbine "TargetFrames" unit frames addon.

### toc.xml
```xml
<?xml version="1.0" encoding="UTF-8"?>
<Addon Author="porten" APIVersion="10" Name="BuffFilter_IntegrationDemo" Description="Demo app to showcase 3rd-party unit frames integration with BuffFilter.">
	<Script Name="BuffFilter_IntegrationDemo.lua"/>    
</Addon>
```

### BuffFilter_IntegrationDemo.lua
```lua
require "Apollo"
require "Window"

local BuffFilter_IntegrationDemo = {}
local BF

function BuffFilter_IntegrationDemo:new(o)
	o = o or {}
	setmetatable(o, self)
	self.__index = self 
	return o
end

function BuffFilter_IntegrationDemo:Init()
	-- No load-order dependencies to BuffFilter are required
	Apollo.RegisterAddon(self, false, "BuffFilter_IntegrationDemo", nil)
end

function BuffFilter_IntegrationDemo:OnLoad()
	-- Event "BuffFilter_RegisterSupportedAddons" is fired several times in the first 30 seconds after loading
	Apollo.RegisterEventHandler("BuffFilter_RegisterSupportedAddons", "OnRegisterSupportedAddons", BuffFilter_IntegrationDemo)
end

function BuffFilter_IntegrationDemo:OnRegisterSupportedAddons()
	-- Ref to BF for functions and enums
	BF = Apollo.GetAddon("BuffFilter")
	
	-- Build configuration matching your custom unit frames replacement addon
	-- In this case; the "TargetFrame" stock UI
	local tAddonDetails = {
		tTargetType = {
			[BF.eTargetTypes.Player] = "luaUnitFrame",
			[BF.eTargetTypes.Target] = "luaTargetFrame",
			[BF.eTargetTypes.Focus] = "luaFocusFrame"
			-- [BF.eTargetTypes.TargetOfTarget] = "..." -- Not supported in TargetFrame
		},
		tBuffType = {
			[BF.eBuffTypes.Buff] = "BeneBuffBar",
			[BF.eBuffTypes.Debuff] = "HarmBuffBar"
		},
		fDiscoverBar =
			function(addon, strTargetType, strBuffType)
				return addon[strTargetType].wndMainClusterFrame:FindChild(strBuffType)
			end,
			
		-- fFilterBar and fSortBar are optional and typically not needed. 
		-- If you use the BuffContainerWindow control just leave out these two values,
		-- and they will default to BuffFilter.[Filter/Sort]StockBar.
		
		-- For demo purposes, specify my own filtering and sorting functions:
		fFilterBar = BuffFilter_IntegrationDemo.Filter,
		fSortBar = BuffFilter_IntegrationDemo.Sort,
	}

	-- Register the above configuration for the TargetFrame addon, 
	-- replacing any existing (built-in or previously registered) configuration.
	BF:RegisterSupportedAddon("TargetFrame", tAddonDetails)
end

function BuffFilter_IntegrationDemo.Filter(wndBuffBar, eTargetType, eBuffType, strAddonName, tAddonDetails)
	-- Custom filtering override function. Log and pass it on to stock/default filtering function.
	Print("Filtering for '" .. strAddonName .. "': " .. eTargetType .. "/" .. eBuffType)	
	BF.FilterStockBar(wndBuffBar, eTargetType, eBuffType, strAddonName, tAddonDetails)
end

function BuffFilter_IntegrationDemo.Sort(wndBuffBar, eTargetType, eBuffType, strAddonName, tAddonDetails)
	-- Custom sorting override function. Log and pass it on to stock/default sorting function.
	Print("Sorting for '" .. strAddonName .. "': " .. eTargetType .. "/" .. eBuffType)
	BF.SortStockBar(wndBuffBar, eTargetType, eBuffType, strAddonName, tAddonDetails)
end

BuffFilter_IntegrationDemo:Init()
```

## API specification
Before 
### Event: BuffFilter_RegisterSupportedAddons
The event `BuffFilter_RegisterSupportedAddons` is fired when BuffFilter is ready to register 3rd party configurations. 

The event has no parameters.

To avoid dependency/load-time ordering issues, the event is fired multiple times during the first 30 seconds after BuffFilter is fully loaded. Re-registering your addon each time the event is received is perfectly safe.

### Function: RegisterSupportedAddon
As response to the `BuffFilter_RegisterSupportedAddons` event, your unit frame addon should call function
`BuffFilter:RegisterSupportedAddon(strAddonName, tAddonDetails)`

* `strAddonName` is the name of your unit frame addon (so your addon can be located via `Apollo.GetAddon(strAddonName)`.
* `tAddonDetails` specifies how to "dig out" the buff/debuff bars inside your unit frame addon.

### Data structure: tAddonDetails
`tAddonDetails` is a table with the following properties:

#### tTargetType (required)
Table containing (typically 3 or 4) key/value pairs, one pair for each target-type of bar your addon supports. F.ex. one pair for the Player-frame, one pair for the Target frame etc.

The key must be one of `BuffFilter.eTargetType`. The value must be whatever you need to locate the bar of this type inside your addon (as input to `fDiscoverBar`).

Typically, you'll want to provide details for Player, Target and Focus frames. And only supply values for TargetOfTarget if your unit frame addon actually has buff-bars for TargetOfTarget.

#### tBuffType (required)
Each target frame (as specified in tTargetType) normally has two distinct bars; buffs and debuffs. 

#### fDiscoverBar (required)
The `fDiscoverBar` property is a function taking 3 parameters:
* `addon`: Reference to your addon
* `strTargetType`: One of the specified values in tTargetType
* `strBuffType`: One of the specified values in tBuffType

The fDiscoverBar is called for every possible combination of strTargetType*strBuffType, and should return a reference to the buff-bar to be filtered. 

#### fFilterBar / fSortBar (optional)
Functions taking 5 input parameters: `wndBuffBar, eTargetType, eBuffType, strAddonName, tAddonDetails)`.
These functions are responsible for actually filtering or sorting individual buffs on the `wndBuffBar` (buff container control) located via fDiscoverBar.

If you addon use the stock `BuffContainerWindow` controls, you don't have to specify these.

