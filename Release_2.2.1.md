# Changes in software but still on a branch

## Changes to make on specific instruments when releasing

### All instruments

- Ticket 1541: Pay particular attention to the period tab when comparing DAE settings before/after deployment as it has undergone some significant changes.
- Ticket 1446: Confirm that the instrument configurations are being stored in a remote repository. See [here](https://github.com/ISISComputingGroup/ibex_developers_manual/wiki/First-time-installing-and-building-(Windows)#setting-up-a-configurations-directory) for how to set this up.
- Ticket 1664: Review the configurations, components and synoptics for all instruments and adjust references to `EUROTHERM_nn` IOCs to `EUROTHRM_nn`, and PVs from `EUROTHERMn` to `EUROTHERM_0n`.

## Summary of all changes

| Ticket | Type  | Change |
| ------ | ----  | ------------- |
|  [#1644](https://github.com/ISISComputingGroup/IBEX/issues/1644) | Major | `EUROTHERM` IOCs have been renamed to `EUROTHRM` for consistency with EPICS 8-character naming to help prevent PV overflow. Eurotherm PVs have been adjusted to the standard format such that `EUROTHERMn` would now be `EUROTHRM_0n`. |

Change Types: 

* Major - Backward compatible breaking change
* Minor - Change in API/functionality
* Patch - Bug fix no change in functionality

# Changes merged into Release_2.1.1
