# Unit frame addon integration
Current versions of BuffFilter come with built-in knowledge of the most popular unit frame addons, such as ForgeUI and PotatoUI.

For BuffFilter to integrate with these addons, detailed information about the addons' internal structure is required. Having this information hardcoded in BuffFilter means that any internal structure change in the addon must be reflected in BuffFilters configuration. Supporting new unit frame addons also requires BuffFilter changes/releases.

As per BuffFilter v6.0, it is possible for unit frame authors to integrate with BuffFilter, not just the other way around.

## Short version
1. Have your addon register as event handler for the "BuffFilter_RegisterSupportedAddons" event.
1. As reaction to the event, call BuffFilter:RegisterSupportedAddon(...). Input is the required configuration-block for BuffFilter to scan/filter your addon.
