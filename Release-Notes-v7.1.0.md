Note that this is a small release made for cycle 2020/02. Changes from [7.0.0](https://github.com/ISISComputingGroup/IBEX/wiki/Release-Notes-v7.0.0), a much bigger release, have also also been deployed since last cycle.

# Highlights and Breaking Changes

| Ticket | Type | Description |
| ------ | ---- | ----------- |
| [#5491](https://github.com/ISISComputingGroup/IBEX/issues/5491) | Minor | Add genie python commands to set email or SMS alerts when blocks go in/out of ranges, see [here](https://github.com/ISISComputingGroup/ibex_user_manual/wiki/Alerts-on-Blocks) on how to use |

# Instrument Specific Changes

| Instrument| Ticket | Type  | Change |
| --------- | ------ | ------| ------------- |
| SANS2D | [#4559](https://github.com/ISISComputingGroup/IBEX/issues/4559) | Minor | Added gauge controls to Vacuum screen |
| SANS2D | [#4592](https://github.com/ISISComputingGroup/IBEX/issues/4592) | Minor | Added support for scraper aperture |
| SANS2D | [#4568](https://github.com/ISISComputingGroup/IBEX/issues/4568) | Minor | Added OPI for control of aperture and guides |
| SANS2D | [#4590](https://github.com/ISISComputingGroup/IBEX/issues/4590) | Minor | Adds post-begin and pre-end run commands for SANS2D auto-shutter. |

# Devices

### Newly supported devices

| Ticket | Device |
| ------ | ------|

### Modified devices

| Ticket | Type | Device | Change |
| ------ | --- |------| ------------- |
| [#5326](https://github.com/ISISComputingGroup/IBEX/issues/5326) | Minor | Mezei spin flipper | Tidied up the way it communicates with the device |
| [#5519](https://github.com/ISISComputingGroup/IBEX/issues/5519) | Patch | Galil motion controllers | Reduce polling rate for axes which are not moving, to reduce CPU load. |
| [#5395](https://github.com/ISISComputingGroup/IBEX/issues/5395) | Patch | Jasco 4180 | Fixed issue where sending multiple setpoints in quick succession may not get through to the device |

### Reflectometry server

| Ticket | Type | Change |
| ------ | --- | ------------- |

#  IBEX Client

### Configurations

| Ticket | Type  | Change |
| ------ | ----  | ------------- |
| [#5503](https://github.com/ISISComputingGroup/IBEX/issues/5503) | Patch | Add linux version of the ibex client |

### Script Generator
| Ticket | Type  | Change |
| ------ | ----  | ------------- |
| [#4172](https://github.com/ISISComputingGroup/IBEX/issues/4172) | Minor | Added functionality for specifying the estimated time for a script (see [here](https://github.com/ISISComputingGroup/ibex_user_manual/wiki/Writing-Script-Definitions) for how to use. |
| [#5348](https://github.com/ISISComputingGroup/IBEX/issues/5348) | Minor | Can now overwrite as well as append parameters from a data file |
| [#5122](https://github.com/ISISComputingGroup/IBEX/issues/5122) | Minor | Allow selecting multiple lines and duplicating/moving/deleting |
| [#5418](https://github.com/ISISComputingGroup/IBEX/issues/5418) | Minor | Add Jenkins stand-alone release pipeline for the script generator|

### Other

| Ticket | Type  | Change |
| ------ | ----  | ------------- |
| [#5463](https://github.com/ISISComputingGroup/IBEX/issues/5463) | Minor | GUI will now fallback to the bundled Python if the installed Python is not available, making it easier to install the GUI on machines that are not the NDX |

# genie_python

| Ticket | Type  | Change |
| ------ | ------| ------------- |
| [#5087](https://github.com/ISISComputingGroup/IBEX/issues/5087) | Minor | Remove the genie_python SECI API |

# Other

| Ticket | Type  | Change |
| ------ | ------| ------------- |
| [#5201](https://github.com/ISISComputingGroup/IBEX/issues/5201) | Minor | Added alert on motor details screen if motor and encoder steps go out of sync |
| [#5298](https://github.com/ISISComputingGroup/IBEX/issues/5298) | Minor | Stream live vies into Kafka to test ESS datastreaming software |

# Internal changes

| Ticket | Type  | Change |
| ------ | ------| ------------- |
| [#4878](https://github.com/ISISComputingGroup/IBEX/issues/4878) | Patch | Run DBUnitChecker under python 3 |


Change Types: 

* Major - Backward compatible breaking change
* Minor - Change in API/functionality
* Patch - Bug fix no change in functionality