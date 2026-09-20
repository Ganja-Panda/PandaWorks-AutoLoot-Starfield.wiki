# Core Concepts

PWAL is a distributed framework, not one universal loot loop. CK records configure independent Magic Effects; Papyrus services then scan, validate, process, and route candidates.

## Processing order

1. A configured effect chooses a radius, scan mode, active list, behavior flags, and loot-group code.
2. The scanner locates references by form type, one keyword, or a list of keywords.
3. Validation rejects unavailable/unloaded objects, protected sources, blocked locations, already-processed corpses, invalid actor contexts, and disallowed theft.
4. A specialized path handles a loose object, container, corpse, activator, spell activation, or nonlethal harvest.
5. Destination resolution applies forced rules, a leaf-category override, then the default destination.

## Runtime and controls

Loot processing is gated until PWAL has initialized successfully. Looting can be paused globally without changing filters or destinations. “Always Loot” is separately configured in CK and the terminal; it does not turn disabled categories into enabled categories.

## Containers

Containers are source filters, not item categories. Once a configured container is accepted and accessible, PWAL iterates the effect's cached category FormLists and removes only matching items. Each matched loot group resolves its own destination.

Locked containers are skipped unless auto-unlock is enabled. Key locks require the key. Other supported locks require a digipick; when skill checking is enabled, the player's lock capability is respected. PWAL can retrieve a needed key or digipick from PandaWorks Inventory or the Lodge Safe. A successful digipick unlock consumes one digipick and awards 10 XP. Inaccessible locks remain locked.

## Corpses

Corpse processing is distinct from container processing. Only dead actors are accepted. Current corpse handling is category-filtered, not unconditional Take All: matching cached FormLists are transferred to their resolved destinations. A processed corpse is marked to prevent repeat work.

For human corpses, PWAL unequips inventory before transfer and applies a non-playable corpse skin afterward. Optional corpse removal only disables a corpse when its reference is not a quest item and no inventory remains.

## Loose loot and ownership

Loose loot must truly be in the world (`GetContainer()` must be empty), must not be a quest item, and must pass ownership checks. With stealing disabled, owned loose objects and owned containers are rejected. Dead actors are exempt from the ordinary stealing rejection.

When stealing is enabled and hostile stealing is off, PWAL changes ownership on a loose reference before transfer. This “laundering” happens only on the loose-item path. It does not prove that every engine crime or contraband system will be bypassed. When hostile stealing is on, PWAL does not launder the loose reference. Turning stealing off also forces hostile stealing off.

## Protected sources and locations

PWAL never treats the player, PandaWorks Inventory, Lodge Safe, the player/home ship references, their protected ship inventory, or objects contained by the player/PandaWorks Inventory as ordinary loot sources.

Looting in the Lodge, outposts, player homes, and player-ship interiors is separately allowed or blocked. These permissions default off.

## Harvesting

Activator and spell-activation effects use their configured CK behavior. Nonlethal fauna harvesting additionally requires the vanilla nonlethal-harvest condition, a loaded target, activation controls, and the configured harvest spell; PWAL casts the spell and activates the target. Harvest processing does not use ordinary destination transfer code directly.

## Space salvage

Space salvage uses candidate inboxes and dedicated processors rather than the ground scanner. It transfers complete supported salvage inventories to the current home-ship reference. See [Space Salvage](Space-Salvage).
