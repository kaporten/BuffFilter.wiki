# Unit frame addon integration
Current versions of BuffFilter come with built-in knowledge of the most popular unit frame addons, such as ForgeUI and PotatoUI.

For BuffFilter to integrate with these addons, detailed information about the addons' internal structure is required. Having this information hardcoded in BuffFilter means that any internal structure change in the addon must be reflected in BuffFilters configuration. Supporting new unit frame addons also requires BuffFilter changes/releases.

As per BuffFilter v6.0, it is possible for unit frame authors to integrate with BuffFilter, instead of just the other way around. This allows unit frame authors to refactor as they wish without breaking BuffFilter support.

## Short version
1. Have your addon register as event handler for the `BuffFilter_RegisterSupportedAddons` event.
1. As reaction to the event, call `BuffFilter:RegisterSupportedAddon(...)`. Input is the required configuration-block for BuffFilter to scan/filter your addon. 

See the example app below, it's pretty simple.

## API specification
### Event: BuffFilter_RegisterSupportedAddons
The event `BuffFilter_RegisterSupportedAddons` is fired when BuffFilter is ready to register 3rd party configuration. 

The event has no parameters.

To avoid load-time/dependency ordering issues, the event is fired multiple times during the first 30 seconds after BuffFilter is fully loaded. Re-registering your addon each time the event is received is perfectly safe.

### Function: RegisterSupportedAddon
As response to the `BuffFilter_RegisterSupportedAddons` event, your unit frame addon should call function
`BuffFilter:RegisterSupportedAddon(strAddonName, tAddonDetails)`

* strAddonName should be the name of your unit frame addon
* tAddonDetails specifies how to "dig out" the buff/debuff bars inside your unit frame addon

### Data structure: tAddonDetails
The fDiscoverBar parameter should be a function taking 3 parameters:
* addon: Reference to your addon
* strTargetType: One of your specified values in tTargetType
* strBuffType: One of your specified values in tBuffType

The fDiscoverBar is called for every possible combination of strTargetType*strBuffType, and should return a reference to the buff-bar to be filtered. 

(TODO: Further description. For now, just see the example app below)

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