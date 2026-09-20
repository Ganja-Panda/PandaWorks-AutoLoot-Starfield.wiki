# Call Global Functions

PWAL exposes no-argument console bridges through `PWAL:Daemon`. Use this form:

```text
cgf "PWAL:Daemon.FunctionName"
```

Every command routes through PWAL's command service. Individual commands perform the runtime and reference checks required for that action.

## Current commands

| Function | Action |
|---|---|
| `OpenTerminal` | Opens the management terminal |
| `ToggleLooting` | Toggles global looting |
| `ToggleLogging` | Toggles the user log |
| `ToggleStealing` | Toggles stealing; turning it off also turns hostile stealing off |
| `OpenPandaWorks` | Opens PandaWorks Inventory |
| `OpenLodgeSafe` | Opens Lodge Safe |
| `OpenShipCargo` | Opens the valid home ship's cargo |
| `SendPandaWorksToShip` | Moves all PandaWorks Inventory contents to ship cargo |
| `SendResourcesToShip` | Moves configured resource-list items from PandaWorks Inventory to ship cargo |
| `SendPandaWorksToLodge` | Moves all PandaWorks Inventory contents to Lodge Safe |
| `SendValuablesToPlayer` | Moves configured valuable-list items from PandaWorks Inventory to Player |
| `SendCargoHoldToPandaWorks` | Moves all ship cargo to PandaWorks Inventory |

Example:

```text
cgf "PWAL:Daemon.OpenTerminal"
```

## Compatibility aliases

These exact aliases remain in current source:

| Alias | Equivalent current command |
|---|---|
| `OpenHoldingInventory` | `OpenPandaWorks` |
| `MoveAllToShip` | `SendPandaWorksToShip` |
| `MoveResourcesToShip` | `SendResourcesToShip` |
| `MoveInventoryToLodgeSafe` | `SendPandaWorksToLodge` |
| `MoveValuablesToPlayer` | `SendValuablesToPlayer` |
| `MoveAllFromShipToPandaWorks` | `SendCargoHoldToPandaWorks` |

All listed Daemon functions take no arguments and return no value to the console. Backend methods report success internally and may show configured messages. An inventory or transfer command can safely do nothing when a required reference is unavailable or no eligible items exist.

There are no public CGF commands to trigger the space-salvage processors directly.
