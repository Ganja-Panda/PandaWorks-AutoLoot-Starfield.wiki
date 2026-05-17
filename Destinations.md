# Destinations

Destinations control where PWAL sends loot after it decides an item is allowed to be looted.

Categories decide what can be looted.

Destinations decide where that loot goes.

Do not confuse the two.

If a category is turned off, destination settings do not matter for that category. PWAL will ignore it.

## Supported Destinations

PWAL currently supports these destination types:

- Player
- PandaWorks Inventory
- Player Ship Cargo
- Lodge Safe
- The Void, where available

Each destination has a different purpose.

## Player

The Player destination sends loot directly to the player inventory.

Some items always go to the player no matter what.

This is intentional.

Player-routed items usually include things the player should immediately receive, use, unlock, or keep direct control over.

## PandaWorks Inventory

PandaWorks Inventory is PWAL’s dedicated storage container.

It is useful for items you want collected but do not want dumped into your player inventory.

Good examples include:

- Junk
- Misc items
- Contraband
- Overflow loot
- Items you want stored but not carried

PandaWorks Inventory is the safe catch-all destination.

If something goes to PandaWorks Inventory, do not expect it to appear in your player inventory.

That is the point.

## Player Ship Cargo

Player Ship Cargo sends loot to the player’s active home ship cargo hold.

This is useful for resources and crafting materials.

Ship Cargo requires a valid player home ship.

If the player does not have a valid home ship yet, ship cargo actions may fail safely or redirect depending on current framework behavior.

The panda cannot store things in a ship the game has not given you yet.

## Lodge Safe

The Lodge Safe is used as a supported storage destination.

It is available for categories that PWAL allows to be routed there.

Not every item belongs in the Lodge Safe.

If an item is forced to the player, it goes to the player.

## The Void

The Void is a disposal-style destination.

Items sent to The Void are not stored normally.

Use this only for items you are comfortable destroying or disposing of.

If you send something to The Void, do not expect to get it back.

The Void eats. The Void does not run customer service.

## Default Destination Behavior

PWAL has backend default routing behavior.

By default, normal configurable loot is safe and predictable.

Some categories can be changed by the player.

Some categories cannot.

If a destination option is not exposed in the menu, that usually means the framework is handling it directly.

Not every backend rule needs to be player-facing.

## Forced Destinations

Some item groups ignore normal destination settings.

This is intentional.

Certain items must go to specific destinations for safety, progression, or gameplay reasons.

## Always Forced To Player

Some items always go directly to the player.

Examples include:

- Credits
- Keycards
- Skill magazines
- Landmark books
- Collectibles
- Certain activator-based pickups
- Quest/progression items when detected by the game

These are not normal storage loot.

They are direct acquisition items.

If PWAL sent these to random storage, it could break progression, confuse players, or make important pickups harder to track.

So they go to the player.

Do not report this as a destination bug.

It is working as intended.

## Collectibles

Collectibles always go to the player.

PWAL may classify several old misc collectible groups under Collectibles, but the routing rule is simple:

Collectibles go to Player.

This prevents collectible pickups from disappearing into storage and making players think the mod ate them.

The panda does not get to hoard your action figures.

## Contraband Routing

Contraband is special.

Starfield’s contraband scan system can cause problems if automated systems move contraband into the wrong place.

By default, contraband routes to PandaWorks Inventory.

This is intentional.

Contraband in the player inventory can get the player busted.

Contraband in normal ship cargo can also cause scan problems depending on shielded cargo and scan-jammer conditions.

PandaWorks Inventory gives PWAL a safer place to collect contraband without immediately throwing the player into another arrest loop.

If you want to smuggle contraband, move it manually when you are ready.

PWAL is trying to avoid space jail stupidity.

## Destination Menus

Destination menus let you choose where supported configurable categories should route.

Read the menu text.

If a category says it is routed to PandaWorks Inventory, that is where it goes.

If it says Player Ship Cargo, it goes to ship cargo if ship cargo is available.

If it says Player, it goes to the player.

If you click through destination options too fast and choose the wrong one, PWAL will still obey.

The panda has no moral compass. It follows settings.

## Why Some Categories Are Not Exposed

Some categories exist in backend routing but do not appear as normal player-configurable menu options.

That does not mean they are missing.

It means they are controlled by the framework for safety or consistency.

Examples include categories that must go to Player or PandaWorks Inventory.

Some knobs should not be handed to people who will immediately turn them sideways and complain the machine screams.

## If Loot Goes To The Wrong Place

Check:

- Is the category enabled?
- Did you set that category’s destination?
- Is the item actually in the category you think it is?
- Is the category forced to a specific destination?
- Is the destination available?
- Did the item get routed to PandaWorks Inventory, Ship Cargo, or Lodge Safe instead of Player?

Most destination problems are settings problems.

PWAL sends loot where the routing rules tell it to send loot.

## If Loot Is Missing

Check all possible destinations:

- Player inventory
- PandaWorks Inventory
- Player Ship Cargo
- Lodge Safe

If The Void is enabled and you routed the item there, then it may be gone.

That is what disposal means.

Do not send things to The Void unless you mean it.

## Ship Cargo Problems

If loot is routed to Player Ship Cargo and does not appear there, check:

- Do you have a valid home ship?
- Are you past the point where the game gives you ship access?
- Is the ship cargo reference available?
- Did PWAL redirect the item somewhere safer?
- Are you checking the correct ship?

Ship cargo depends on game state.

This is Starfield, not sorcery.

Although honestly, sometimes there is not much difference.

## Lodge Safe Problems

If loot is routed to the Lodge Safe and does not appear there, check:

- Is Lodge Safe routing enabled?
- Is Lodge looting/storage allowed in settings?
- Are you checking the correct storage?
- Was the item forced somewhere else?
- Did you accidentally route that category to another destination?

## PandaWorks Inventory Problems

If loot is routed to PandaWorks Inventory, open PandaWorks Inventory through the terminal or Utility Device.

Do not expect PandaWorks Inventory loot to appear in your player inventory.

That is the whole point of a separate storage destination.

## Summary

Destinations decide where configurable loot goes.

Categories decide what gets looted.

Forced rules override normal routing when needed.

Collectibles always go to the player.

Contraband defaults to PandaWorks Inventory.

If loot is not where you expected, check your settings before assuming the mod broke.

The panda probably did exactly what it was told to do.

That is usually the problem.