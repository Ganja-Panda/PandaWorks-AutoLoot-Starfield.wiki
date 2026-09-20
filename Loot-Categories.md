# Loot Categories

All loot filters default off. Broad Toggle All rows synchronize their ordered child globals; individual rows can then be changed independently.

## Item categories

- **Weapons:** pistols, rifles, shotguns, heavy weapons, melee weapons, throwables.
- **Armor:** apparel, packs, helmets, spacesuits.
- **Consumables:** aid, chems, drinks, food.
- **Lore:** dataslates, landmark books, skill magazines.
- **Collectibles:** action figures, antiques/toys, creature eggs, plushies, snow globes.
- **Miscellaneous:** ammo, contraband, crafting items, currency, junk, keycards, miscellaneous items, schematics, upgrade modules.
- **Resources:** inorganic common/uncommon/rare/exotic/unique; manufactured tiers 1–3; organic common/uncommon/rare/exotic/unique/legendary and nonlethal harvest; X-Tech.

Several harvested forms reuse the main rarity destination even though they are separate CK-configured scan/effect paths.

## Source categories

Container and corpse filters determine which references may be inspected; enabled item categories determine which contents are removed. Configured source filters include:

- ammo cases, boss chests, chem kits, coolers, dataslate/keycard holders, helmet cases, mannequins, med kits, misc containers/miscboxes, pack stands, resource containers, safes, weapon racks/cases, and contraband containers;
- corpses;
- ship-interior containers;
- asteroid deposits, space debris/cargo, and ship debris.

CK FormLists define the exact records/keywords behind these labels. They are not interchangeable “lists of loot.”

## Forced groups

Enabling a category does not guarantee that its normal destination applies. Landmark books, skill magazines, action figures, snow globes, currency, keycards, schematics, upgrade modules, and X-Tech are forced to Player. Contraband is forced to the Lodge Safe.

## Quest items

The loose-loot path rejects quest items. Container and corpse transfers operate by configured FormLists; corpse cleanup additionally preserves a corpse if the corpse reference is a quest item or any inventory remains.
