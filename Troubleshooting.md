# Troubleshooting

## Nothing loots

Check, in order:

1. Did PWAL report successful initialization?
2. Is global looting on?
3. Is the relevant item category on?
4. For containers, corpses, or space objects, is the source filter also on?
5. Is the player in range and are controls available?
6. Is the location permitted?
7. Is the source owned while stealing is off?
8. Is the selected destination available?

On a new install, looting, categories, and location permissions all default off.

## A container is skipped

The container must match a configured source, be loaded, pass ownership/location checks, and be accessible. Locked containers require auto-unlock. Key locks require the key; other supported locks require a digipick and may require the relevant Security skill when skill checking is on. Inaccessible locks are not opened.

PWAL filters container contents by enabled loot lists. It does not blindly Take All.

## A corpse keeps items

Current corpse processing is filtered. Items outside the configured cached category lists remain. A corpse is disabled only when corpse removal is on, the corpse reference is not a quest item, and no inventory remains.

## Owned loose loot behaves unexpectedly

With stealing off, PWAL rejects owned loose objects. With stealing on and hostile stealing off, the loose-item path changes ownership before transfer. That laundering step is not used for container contents or corpses and is not a guarantee against every engine crime check. Hostile stealing leaves ownership intact.

## Loot went somewhere unexpected

Remember the routing order: forced rule, category override, default. Forced-to-Player groups and contraband-to-Lodge override menus. An unavailable PandaWorks, ship, or Lodge destination falls back to Player. Space salvage always uses home-ship cargo.

Do not rely on The Void: current processors skip its unresolved destination instead of explicitly deleting items.

## Ship-interior or player storage is being ignored

This can be intentional. Player, PandaWorks Inventory, Lodge Safe, current/home ship references, protected ship inventory, and items already inside player/PandaWorks storage are protected sources. Player-ship interior looting also has a separate permission that defaults off.

## Space salvage does not arrive

Confirm that the relevant space source filter and global looting are enabled and that a valid home ship exists. Asteroid and space-cargo support applies only to records carrying PWAL's bridge. Ship debris must have been watched as hostile/targeting the player before death. Current ship, home ship, player-keyword ships, all player-owned ships, and prohibited debris are excluded.

Failed nonempty candidates are retried up to five processing attempts; empty candidates cannot be transferred.

## Terminal or device does not open

The handheld terminal has a five-second readiness delay after alias initialization/load. Wait, then equip it again. The Utility Device and terminal can also be removed through Gameplay Options; re-enable the relevant option if the item is absent.

## Gameplay Options changed more than one setting

“Enable All Categories,” “Enable All Always Loot,” and a concrete Quick Start destination are bulk operations over CK-configured FormLists. “Default” destination is the exception: it preserves existing destination values.

## Logs and bug reports

Toggle logging with:

```text
cgf "PWAL:Daemon.ToggleLogging"
```

PWAL writes to the `PandaWorks AutoLoot` user log. Errors are forced to the Papyrus trace as well. A useful report includes PWAL version, game/platform, exact source and item, settings, destination checked, repeatable steps, and relevant log lines.

See [Support](Support) before reporting an issue.
