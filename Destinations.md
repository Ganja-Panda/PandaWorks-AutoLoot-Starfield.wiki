# Destinations

Normal ground loot resolves a destination in this order: forced rule, leaf-category override, default destination.

| Code | Destination | If unavailable |
|---:|---|---|
| 1 | Player | Uses the configured player reference, then `Game.GetPlayer()` |
| 2 | PandaWorks Inventory | Falls back to Player |
| 3 | Player Ship Cargo / home-ship reference | Falls back to Player |
| 4 | Lodge Safe | Falls back to Player |
| 5 | The Void | Currently resolves to no reference; see warning below |

The new-install default is Player. A leaf-category value of `0` inherits that default.

## Forced routing

These groups always go to Player regardless of menu overrides:

- landmark books and skill magazines;
- action figures and snow globes;
- currency and keycards;
- schematics and upgrade modules;
- X-Tech resources.

Contraband always resolves to the Lodge Safe. The raw contraband destination global in plugin data does not override this runtime rule.

## Category overrides

PWAL has leaf-level destination controls for consumables, armor/apparel, lore, collectibles, corpses, miscellaneous groups, inorganic/manufactured/organic resources, X-Tech, and weapon families. Broad “Send All” menu rows update the ordered destination-global lists; they do not replace forced routing.

Dataslates may explicitly use Default or one of the five destination codes. Other leaf globals use `0` for Default.

## Space salvage

Asteroid-deposit containers, configured generated space cargo, and accepted destroyed hostile ships do not consult normal category destinations. Their dedicated processors transfer the complete source inventory to the home-ship cargo target. If no valid home-ship target exists, processing cannot proceed.

## The Void warning

The terminal exposes The Void, but the current resolver represents it as `None`. Current loose, container, and corpse processors treat a missing destination as a failed/skipped transfer; they do not explicitly destroy the item. Do not rely on The Void as a working deletion destination in this release.
