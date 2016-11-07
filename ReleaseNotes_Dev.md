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
|  [#1717](https://github.com/ISISComputingGroup/IBEX/issues/1717) | Patch | Add precision for TPG readback |
|  [#1768](https://github.com/ISISComputingGroup/IBEX/issues/1768) | Patch | RB number selector not coping with accents |
|  [#1724](https://github.com/ISISComputingGroup/IBEX/issues/1724) | Patch | Fixed a bug where device screens did not get updated properly. |
|  [#1770](https://github.com/ISISComputingGroup/IBEX/issues/1724) | Patch | Fixed a bug which sometimes caused a crash in the Blockserver whilst restarting |

Change Types: 

* Major - Backward compatible breaking change
* Minor - Change in API/functionality
* Patch - Bug fix no change in functionality

# Changes merged into master

## Changes to make on specific instruments when releasing

On IMAT: need to adjust configurations/fins to load new pressure db; also attenuator db file has been renamed
 
### All instruments

| Ticket | Type  | Change |
| ------ | ----  | ------------- |
|  [#1544](https://github.com/ISISComputingGroup/IBEX/issues/1544) | Enhancement | Add IMAT PLC vacuum readback |

### ZOOM COMMISIONAING (Do not transfer until ZOOM commisioning)

- When commissioning Julabo the read termination character may need to be set to be `\n` not `\r\n`.

## Summary of all changes

| Ticket | Type  | Change |
| ------ | ------| ------------- |

Change Types: 

* Major - Backward compatible breaking change
* Minor - Change in API/functionality
* Patch - Bug fix no change in functionality
