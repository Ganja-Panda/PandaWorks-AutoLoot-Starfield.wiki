# Space Salvage

PWAL currently implements three dedicated space-salvage paths:

- configured asteroid mineral/deposit containers;
- configured generated space-cargo containers;
- destroyed hostile ship references detected during player-ship combat.

These are CK-configured integrations, not a radius scan of every object in space.

## How it works

Asteroid and space-cargo records carrying PWAL bridge scripts submit themselves to separate candidate inboxes after their inventory becomes ready. They retry readiness up to five half-second attempts. A repeating Magic Effect drains each inbox every 0.5 seconds while the framework can run.

Ship debris uses a separate detector. Every second it examines the current player ship's combat targets, watches hostile ships (or ships targeting the player ship), and submits them on dying/death. Ships marked with the prohibited keyword are ignored.

Each processor moves the **entire** accepted source inventory to the current home-ship reference. Normal ground category filtering and destination overrides are not used.

## Player-ship protection

The detector rejects:

- the current player ship;
- the home ship;
- ships with the player-ship keyword;
- every ship returned by `Game.GetPlayerOwnedShips()`.

This protection applies even if a player-owned ship becomes a combat target. The ship-debris processor itself only confirms that the submitted ship is available, dead, and nonempty; detection is responsible for hostility and protection checks.

## Requirements and failure behavior

PWAL needs a valid home-ship alias/reference to receive salvage. If none is available, processing pauses. Failed candidates are retried and removed from the inbox after five failed processing attempts. Empty sources are treated as failures.

## Official-content integration

The current plugin directly masters and overrides records from `Starfield.esm`, `sfbgs00d.esm`, `SFBGS004.esm`, `sfbgs007.esm`, `SFBGS008.esm`, `SFBGS047.esm`, `sfbgs003.esm`, and `SFBGS006.esm`. Its container overrides attach the PWAL bridge to configured vanilla/official-content space containers. These dependencies are integrated into the current plugin; the evidence does not show a separate PWAL patch for them.

`ShatteredSpace.esm` and `SFBGS050.esm` are not masters in the current PWAL plugin export, so their presence in the reference archive is not evidence of current direct integration.
