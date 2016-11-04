# Changes in software but still on a branch

## Changes to make on specific instruments when releasing

### All instruments

- Ticket 1541: Pay particular attention to the period tab when comparing DAE settings before/after deployment as it has undergone some significant changes.

## Summary of all changes

| Ticket | Type  | Change |
| ------ | ----  | ------------- |
|  [#1541](https://github.com/ISISComputingGroup/IBEX/issues/1541) | Minor | Modified the layout of the "periods"-tab in experiment setup, so that the window only displays settings relevant to the selected period type / period source (following the layout of the "time channels"-tab) |
|  [#1551](https://github.com/ISISComputingGroup/IBEX/issues/1551) | Minor | Added labels to the file/table selection controls in experiment setup, to clarify which file is currently loaded and which is selected to change to |
|  [#1446](https://github.com/ISISComputingGroup/IBEX/issues/1446) | Minor | Configurations are not pushed to git if you are looking at the wrong branch |
|  [#1724](https://github.com/ISISComputingGroup/IBEX/issues/1724) | Patch | Fixed a bug where device screens did not get updated properly. |
|  [#1767](https://github.com/ISISComputingGroup/IBEX/issues/1767) | Patch | When homing is requested on a McLennan motor, it will execute a constant velocity move until it encounters a limit switch. The McLennan behaviour is described in more detail [here](https://github.com/ISISComputingGroup/IBEX/wiki/McLennan-motors). |
|  [#1717](https://github.com/ISISComputingGroup/IBEX/issues/1717) | Patch | Add precision for TPG readback |
|  [#1768](https://github.com/ISISComputingGroup/IBEX/issues/1768) | Patch | RB number selector not coping with accents |

Change Types: 

* Major - Backward compatible breaking change
* Minor - Change in API/functionality
* Patch - Bug fix no change in functionality

# Changes merged into master

## Changes to make on specific instruments when releasing

### All instruments

- None

## Summary of all changes

| Ticket | Type  | Change |
| ------ | ------| ------------- |

Change Types: 

* Major - Backward compatible breaking change
* Minor - Change in API/functionality
* Patch - Bug fix no change in functionality
