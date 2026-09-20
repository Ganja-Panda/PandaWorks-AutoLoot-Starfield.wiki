# Getting Started

After installing PWAL, allow the initialization notifications to finish. The framework validates its required services and records its save-bound version before enabling runtime processing.

## First setup

1. If needed, enable the **PandaWorks AutoLoot Management Terminal** through Gameplay Options, then open it from the Weapons inventory category.
2. Under **Loot Filters**, enable only the categories and source types you want.
3. Under **Loot Destinations**, choose a default and any category-specific overrides.
4. Review **Settings** for radius, location access, unlocking, corpse removal, and stealing.
5. Turn looting on from Utilities, Gameplay Options, or `cgf "PWAL:Daemon.ToggleLooting"`.
6. Test with a small, ordinary loose item before enabling broad container, corpse, or space filters.

## Defaults on a new install

| Setting | Default |
|---|---:|
| Looting | Off |
| All loot/category toggles | Off |
| Default destination | Player |
| Interior radius | 8 |
| City radius | 32 |
| Wilderness radius | 64 |
| Loot in Lodge, outposts, player homes, ships | Off |
| Auto-unlock / skill check | Off / Off |
| Remove emptied corpses | Off |
| Stealing / hostile stealing | Off / Off |
| Logging | Off |

Category-specific destination globals normally use `0`, meaning “use the default destination.” Forced routing still takes priority; see [Destinations](Destinations).

## Two portable interfaces

- The weapon-category terminal opens the complete configuration interface.
- The Utility Device opens the smaller utilities interface for looting state, inventories, and transfers.

Gameplay Options can add or remove either item without disabling PWAL itself.
