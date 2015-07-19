	--[[
		BuffFilter Integration Demo	
	--]]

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
		local tAddonConfig = {
			tTargetType = {
				[BF.eTargetTypes.Player] = "luaUnitFrame",
				[BF.eTargetTypes.Target] = "luaTargetFrame",
				[BF.eTargetTypes.Focus] = "luaFocusFrame"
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
		BF:RegisterSupportedAddon("TargetFrame", tAddonConfig)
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