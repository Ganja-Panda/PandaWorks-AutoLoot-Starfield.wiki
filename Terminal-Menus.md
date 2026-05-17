# Terminal Menus

PandaWorks AutoLoot uses in-game terminal menus for configuration and utility access.

The terminal system is the main control center for PWAL.

If you want to change what gets looted, where loot goes, or how PWAL behaves, start with the terminal.

## Main Terminal

The main terminal is the **PandaWorks AutoLoot Terminal**.

It is found in the **Weapons** section of your inventory.

Use this terminal for full setup and configuration.

The main terminal is where you control:

- Loot categories
- Loot destinations
- General settings
- Always Loot settings
- Utility menus
- Inventory access
- Transfer tools

If you are setting up PWAL for the first time, use the main terminal.

## Utility Terminal

PWAL also has a utility terminal opened by the **PandaWorks Utility Device**.

The utility terminal is for quick access.

Use it for common actions like:

- Opening PandaWorks Inventory
- Opening Lodge Safe
- Opening Player Ship Cargo
- Moving items between supported containers
- Toggling looting
- Toggling logging

The utility terminal is not meant to replace the main setup terminal.

Use the main terminal for full configuration.

Use the utility terminal for quick actions.

## Loot Category Menus

Loot category menus control what PWAL is allowed to loot.

Categories are filters.

If a category is turned off, PWAL ignores that category.

Examples include:

- Weapons
- Armor
- Ammo
- Aid
- Chems
- Food
- Drinks
- Books
- Dataslates
- Resources
- Collectibles
- Junk
- Containers
- Corpses

If something is not being looted, check the category menu first.

Do not assume PWAL is broken because you left the category off.

## Destination Menus

Destination menus control where loot goes.

Destinations are separate from categories.

A category can be enabled and still route somewhere other than the player.

Supported destinations include:

- Player
- PandaWorks Inventory
- Player Ship Cargo
- Lodge Safe
- The Void, where available

Example routing:

- Weapons → Player
- Armor → Player
- Resources → Player Ship Cargo
- Collectibles → Lodge Safe
- Junk → PandaWorks Inventory
- Contraband → PandaWorks Inventory

If loot is missing from your player inventory, check where you told PWAL to send it.

## General Settings Menu

The General Settings menu controls broad PWAL behavior.

This may include settings such as:

- Internal scan radius
- City scan radius
- Wilderness scan radius
- Lodge looting toggle
- Outpost looting toggle
- Player home looting toggle
- Ship looting toggle

Exact options may change as PWAL develops.

## Always Loot Menu

The Always Loot menu controls categories that can continue being looted even when normal looting is paused.

Important:

Always Loot does not mean every item gets looted.

The filter still needs to be enabled.

If the category is turned off, Always Loot will not magically override everything.

The panda is trained. It is not psychic.

## Inventory Utilities Menu

Inventory utility menus let you open supported storage locations.

These may include:

- PandaWorks Inventory
- Lodge Safe
- Player Ship Cargo

These are convenience tools.

They let you access PWAL-supported storage without physically walking to every container.

## Transfer Utilities Menu

Transfer utilities move items between supported containers.

Common transfer actions may include:

- Send Cargo Hold to PandaWorks
- Send PandaWorks to Ship
- Send PandaWorks to Lodge
- Send Resources to Ship
- Send Valuables to Player

Transfers are not the same thing as auto-looting.

Auto-looting collects nearby loot.

Transfers move items that are already stored.

If a transfer does nothing, check whether the source container actually has anything to move.

## Toggle Menus

Some menus use toggle states.

A toggle usually means the menu item cycles between enabled and disabled states.

If a terminal item says something like ON or OFF, read it before clicking like a caffeinated raccoon.

The text is there for a reason.

## Refreshing Menu Items

Some terminal menus refresh after you select an option.

This is normal.

PWAL uses refreshed terminal text to show updated values.

Examples include:

- Toggle states
- Radius values
- Destination names
- Always Loot states

If the menu redraws after clicking, that does not mean it crashed.

It means the terminal updated.

## Terminal Tokens

Some menu text uses replacement tokens.

These are the dynamic values shown in terminal entries.

Examples:

- Current toggle state
- Current destination
- Current radius setting
- Current enabled/disabled state

If a token looks wrong, report it as a terminal display issue.

If the setting still works, say that too.

Display bugs and functional bugs are not the same beast.

## Player Choices Matter

PWAL gives players control.

That means your terminal settings matter.

Before reporting a bug, check:

- Is looting enabled?
- Is the category enabled?
- Is the destination correct?
- Is the location allowed?
- Is the scan radius high enough?
- Is the storage destination available?

Most “PWAL lost my item” reports are really “PWAL sent the item exactly where the player told it to go.”

## Main Terminal vs Utility Device

Use the correct tool.

### Use the Main Terminal for:

- First-time setup
- Loot category configuration
- Destination configuration
- General settings
- Always Loot setup
- Full framework configuration

### Use the Utility Device for:

- Quick storage access
- Quick transfer tools
- Opening PandaWorks Inventory
- Opening Lodge Safe
- Opening Player Ship Cargo
- Toggling looting/logging during gameplay

If you are configuring the framework, use the main terminal.

If you are just managing storage, use the utility device.

## If A Menu Option Does Nothing

Check what the option is supposed to do.

Some options depend on game state.

Examples:

- Ship Cargo requires a valid home ship.
- Lodge Safe requires the Lodge Safe reference.
- Transfer options require items in the source container.
- Some location settings only matter in specific locations.
- Disabled categories will not loot, even if destinations are set.

Do not assume a button is broken just because it had nothing valid to operate on.

## If The Terminal Is Missing

Check installation first.

The main terminal should be in the **Weapons** section of your inventory.

If it is missing, check:

- Is PWAL enabled?
- Did the scripts install?
- Did the plugin load?
- Did the quest initialize?
- Are you using the current release?

If the terminal never appears, that is likely an install or initialization problem.

## If The Utility Terminal Is Missing

The Utility Device is separate from the main terminal.

If the main terminal works but the Utility Device does not, report it as a Utility Device issue.

If neither works, check installation first.

## Recommended Setup Flow

For first-time setup:

1. Open the PandaWorks AutoLoot Terminal from the Weapons section.
2. Enable the loot categories you want.
3. Set destinations for those categories.
4. Review general settings.
5. Enable looting.
6. Test with a small amount of loot.
7. Use the Utility Device later for quick access and transfers.

Do not start by enabling every category, maxing every radius, and looting half a city.

That is how you summon the Bethesda goblin.

## Summary

Terminal menus are the control system for PWAL.

Categories decide what can be looted.

Destinations decide where loot goes.

Settings decide how the framework behaves.

Utilities give quick access to storage and transfers.

Read the menu text.

The terminal is trying to help you. Mostly.