# Terminal Menus and Gameplay Options

PWAL has two terminal records and a native Gameplay Options bridge.

## Management Terminal

The **PandaWorks AutoLoot Management Terminal** is the complete interface. Its current CK menu tree contains:

- **Loot Filters**
  - Weapons, Armor, Weapons & Armor
  - Consumables
  - Books, DataSlates & Skill Mags
  - Collectibles
  - Miscellaneous
  - Resources: inorganic, organic, manufactured
  - Containers & Corpses: loot storage, utility storage, and space
- **Loot Destinations**
  - Weapons, Armor, Weapons & Armor
  - Consumables
  - DataSlates/lore
  - Collectibles
  - Miscellaneous
  - Resources: inorganic, organic, manufactured
- **Settings**
  - General
  - Containers & Corpses
  - Stealing
  - Always Loot
- **Utilities**
  - Inventories
  - Transfer Items

Toggle pages are backed by ordered FormLists: row order matters. Toggle All changes every child and is resynchronized after individual changes. Destination pages use the same ordered-list pattern for Send All and leaf overrides.

## Settings

General settings cycle these exact radii:

- Interior: 2, 4, 8, 16, 32, 64 (default 8)
- City: 8, 16, 32, 64 (default 32)
- Wilderness: 32, 64, 128 (default 64)

General also controls permission to loot in the Lodge, outposts, player homes, and ships. Containers & Corpses controls auto-unlock, lock-skill checking, and removal of safely emptied corpses. Stealing controls stealing and hostile stealing; hostile stealing cannot remain on when stealing is off.

## Utilities terminal

The smaller Utility Device terminal provides a looting toggle, inventory access, and transfer actions. Logging is available through the public CGF command, but the current utility-menu script exposes only the looting-state toggle.

## Gameplay Options

The **Quick Start** group can enable all standard categories, enable all Always Loot entries, choose a bulk destination, add/remove the handheld terminal and Utility Device, and enable looting.

The **Gravitic Stowage Matrix** option manages one Gravitic Chronomark with Disabled, 25%, 50%, 75%, and Weightless profiles. A selected profile applies weight-modifier OMODs for ammo, armor/apparel, books/dataslates, consumables, junk/misc, resources, and weapons. Disabling removes the Chronomark; it does not disable PWAL.

## Portable terminal timing

The handheld terminal input waits five seconds after alias initialization or loading a save. Equipping it before that delay causes it to be unequipped without opening. The Utility Device waits 0.1 seconds and activates its placed terminal reference.
