# PandaWorks AutoLoot for Starfield

PandaWorks AutoLoot (PWAL) is a configurable loot-routing and inventory-logistics framework. It finds supported loot, validates whether it may be processed, and sends it to the configured destination.

The current implementation is version **1.2.1**. It supports loose loot, filtered containers, filtered corpses, harvest paths, and a separate space-salvage pipeline for configured asteroid deposits, space-cargo containers, and destroyed hostile ships.

## Start here

- [Installation](Installation)
- [Quick Start](Quick-Start)
- [Core Concepts](Core-Concepts)
- [Loot Categories](Loot-Categories)
- [Destinations](Destinations)
- [Terminal Menus and Gameplay Options](Terminal-Menus)
- [Space Salvage](Space-Salvage)
- [Troubleshooting](Troubleshooting)

## Important defaults

On a new install, looting and category filters are off. The default destination is Player. Internal, city, and wilderness radii are 8, 32, and 64 respectively. Location permissions, auto-unlock, corpse removal, stealing, hostile stealing, and logging also default off.

PWAL does not run its loot processors until startup validation and initialization complete.

## What controls behavior

PWAL is Creation Kit-configured and Papyrus-executed. Individual Magic Effects select their scan mode, lists, flags, and loot-group code; shared scripts perform scanning, validation, processing, and routing. This is why two categories using the same script can behave differently.

For help, see [Support](Support).
