# Installation

Install the current PWAL release as a complete package and enable its plugin. Do not mix scripts or plugin files from different PWAL versions.

## Required masters

The current PWAL plugin export has hard master references to:

- `Starfield.esm`
- `sfbgs00d.esm`
- `SFBGS004.esm`
- `sfbgs007.esm`
- `SFBGS008.esm`
- `SFBGS047.esm`
- `sfbgs003.esm`
- `SFBGS006.esm`

Those files must be present and enabled for the plugin to load. `ShatteredSpace.esm` and `SFBGS050.esm` are not current PWAL masters.

## First launch

1. Install the plugin and all packaged scripts.
2. Enable the plugin and fully restart the game.
3. Load a save and wait for PWAL's initialization result.
4. Use Gameplay Options for Quick Start and other high-level controls, or open the handheld terminal from the Weapons inventory category for detailed configuration.

On a first install, PWAL sets the default destination to Player, marks the framework installed, and stores version 1.2.1 in save-bound globals. Other plugin defaults remain in effect: looting, categories, logging, location permissions, unlocking, corpse removal, and stealing are off.

## Updating

Replace the old release with one complete newer release, then restart the game. During load-game maintenance PWAL blocks looting, compares the stored version to the script's expected version, performs its current reconciliation, writes 1.2.1, and resumes only after validation succeeds.

Do not hot-swap Papyrus files while a game session is running. Do not install historical separate patches unless the current release package explicitly includes or requires them; the present plugin already contains its configured official-content overrides.

## Removing

The inspected implementation contains internal install-state support but no documented player-facing uninstall workflow. Follow the release page or mod manager instructions for the distributed package, and keep a backup save. Removing a scripted mod from an active save can leave save-bound state behind.
