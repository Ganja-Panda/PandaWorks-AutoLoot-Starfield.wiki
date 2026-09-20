# Utility Device

The PandaWorks Utility Device is a portable entry point to PWAL's smaller utilities terminal. Gameplay Options can add or remove it from the player inventory without changing PWAL's runtime state.

Equip/use the device from inventory. Its script waits briefly for menu state to settle, then activates the configured utility-terminal reference.

## Available actions

The current utility interface supports:

- toggle looting;
- open Lodge Safe;
- open PandaWorks Inventory;
- open home-ship cargo;
- move all ship cargo to PandaWorks Inventory;
- move all PandaWorks Inventory contents to ship cargo;
- move all PandaWorks Inventory contents to Lodge Safe;
- move configured resource-list items from PandaWorks Inventory to ship cargo;
- move configured valuable-list items from PandaWorks Inventory to Player.

Transfers act on items already in storage. They do not scan nearby objects and do not use normal destination resolution. Ship actions require a valid home ship; Lodge and PandaWorks actions require their configured references.

The Utility Device is not the full configuration terminal. Use the management terminal for detailed filters, destinations, radii, location permissions, unlocking, stealing, and Always Loot settings. Gameplay Options provides Quick Start controls, interface-item toggles, looting state, and Gravitic Stowage Matrix configuration.

To inspect space-salvage results, open home-ship cargo. Supported space salvage is routed there directly.
