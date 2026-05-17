# Utility Device

The PandaWorks Utility Device is a portable shortcut for accessing PWAL utility tools from your inventory.

It is not the main setup terminal.

The main setup terminal is the **PandaWorks AutoLoot Terminal** found in the **Weapons** section of your inventory.

The Utility Device is for quick access after PWAL is already installed and configured.

## What It Does

The Utility Device opens the PandaWorks utility terminal.

From there, you can quickly access common tools such as:

- PandaWorks Inventory
- Lodge Safe
- Player Ship Cargo
- Transfer utilities
- Looting toggle
- Logging toggle

The exact options may change as PWAL develops.

## Where To Find It

The Utility Device is added to your inventory by PWAL.

Look for it in your inventory after installation.

If the device is missing, check the following:

- The mod is installed correctly.
- The plugin is enabled.
- The scripts are installed.
- The quest initialized correctly.
- You are using the current release.

## How To Use It

Open your inventory and use the **PandaWorks Utility Device**.

After using it, the utility terminal should open.

This behaves like a portable terminal item.

It is meant to save time so you do not need to dig through the full main terminal for common actions.

## Utility Device vs Main Terminal

There are two different terminal access points in PWAL.

### PandaWorks AutoLoot Terminal

This is the main configuration terminal.

Use it for:

- Loot category setup
- Destination setup
- General settings
- Always Loot settings
- Full framework configuration

This terminal is found in the **Weapons** section of your inventory.

### PandaWorks Utility Device

This is the quick-access utility terminal.

Use it for:

- Opening storage
- Moving items between supported containers
- Quick looting toggle access
- Quick logging toggle access

Do not confuse the two.

If you are setting up PWAL for the first time, use the main PandaWorks AutoLoot Terminal.

If you already configured PWAL and just need quick tools, use the Utility Device.

## Available Utility Actions

The Utility Device may provide access to:

- Open PandaWorks Inventory
- Open Lodge Safe
- Open Player Ship Cargo
- Send PandaWorks Inventory to Ship Cargo
- Send PandaWorks Inventory to Lodge Safe
- Send Resources to Ship Cargo
- Send Valuables to Player
- Send Cargo Hold to PandaWorks Inventory
- Toggle Looting
- Toggle Logging

Some actions depend on game state.

For example, ship cargo requires a valid player home ship.

If you do not have a valid home ship yet, ship cargo actions may not work.

## Storage Access

The Utility Device can open supported storage locations directly.

Supported storage access may include:

- PandaWorks Inventory
- Lodge Safe
- Player Ship Cargo

This is meant for convenience.

It does not mean those containers are physically nearby.

PWAL treats them as framework storage destinations.

## Transfer Utilities

Transfer utilities move items between supported containers.

Transfers are not the same thing as auto-looting.

Auto-looting collects nearby loot.

Transfers move items that are already stored.

Do not confuse those two systems.

## Ship Cargo Warning

Player Ship Cargo depends on the player having a valid home ship.

If you are early in the game and do not have a valid home ship, ship cargo tools may fail or be unavailable.

That is expected.

The game cannot open cargo for a ship the player does not properly have yet.

## If The Utility Device Does Not Open

Check this first:

- Did PWAL install correctly?
- Is the plugin enabled?
- Are the scripts installed?
- Did the Utility Device get added to your inventory?
- Does the main PandaWorks AutoLoot Terminal work?
- Are you using the current release?
- Did you test on a clean game launch after installing?

If the main terminal works but the Utility Device does not, report it as a Utility Device issue.

If neither terminal works, the problem is probably installation or quest initialization.

## If A Utility Action Does Nothing

Check the action you are trying to use.

Some actions require valid storage references.

Examples:

- Ship Cargo requires a valid home ship.
- Lodge Safe requires the Lodge Safe reference to be available.
- PandaWorks Inventory requires the PWAL storage reference to exist.
- Transfer actions require items to actually exist in the source container.

If you tell PWAL to move items from an empty container, nothing dramatic happens.

There was nothing to move.

## Recommended Use

Use the main PandaWorks AutoLoot Terminal to configure PWAL.

Use the Utility Device during gameplay for quick access.

Basic flow:

1. Configure PWAL with the main terminal.
2. Enable the loot categories you want.
3. Set destinations.
4. Enable looting.
5. Use the Utility Device later for storage and transfer tools.

## Important

The Utility Device is not a cheat menu.

It does not create free items.

It does not unlock progression.

It does not magically fix bad settings.

It is a convenience device for accessing PWAL utility functions.

If your categories and destinations are wrong, the Utility Device will not save you from your own choices.

The panda obeys. That is sometimes the problem.