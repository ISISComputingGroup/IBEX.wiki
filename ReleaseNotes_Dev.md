These changes in software but still on a branch. Once they have been reviewed and merged these tickets will be put on the [Release Notes Master page](ReleaseNotes_Master)

## Update Information

As of [#4112](https://github.com/ISISComputingGroup/IBEX/issues/4112) GEM will need the `jaws.cmd` updated in `C:\Instrument\settings` to that in `EPICS\support\motorExtensions`.

When deploying [#3562](https://github.com/ISISComputingGroup/IBEX/issues/3562), ask the scientists whether they would like any customisation of their GUI banner (PV displays, new buttons, button size/colour). With [#2442](https://github.com/ISISComputingGroup/IBEX/issues/2442) instrument-specific records can be defined which could be used for buttons.

## Summary of all changes

| Ticket | Type  | Change |
| ------ | ----  | ------------- |
| [#3243](https://github.com/ISISComputingGroup/IBEX/issues/3243) | Minor | Web Dashboard: flag an error if instrument time and webserver time are different |
| [#651](https://github.com/ISISComputingGroup/IBEX/issues/651)   | Minor | HIFI Cryomag IOC/emulator/OPI/tests |
| [#3404](https://github.com/ISISComputingGroup/IBEX/issues/3404) | Minor | Added IOC to display Status of the Kicker PSU |
| [#3562](https://github.com/ISISComputingGroup/IBEX/issues/3562) | Minor | Added customisable buttons to the GUI banner. |
| [#2442](https://github.com/ISISComputingGroup/IBEX/issues/2442) | Minor | INSTETC loads custom_records.db in the configurations directory for defining instrument-specific records |
| [#4624](https://github.com/ISISComputingGroup/IBEX/issues/4624) | Minor | IBEX GUI: Improvements to setting IOC macros |
| [#4619](https://github.com/ISISComputingGroup/IBEX/issues/4624) | Minor | IBEX GUI: Added coloured border around PVs in the synoptic to indicate alarms |
| [#4190](https://github.com/ISISComputingGroup/IBEX/issues/4190) | Minor | Reflectometry: beamline message PV changed from string to char array, increasing max message length |
| [#4056](https://github.com/ISISComputingGroup/IBEX/issues/4056) | Minor | Nimrod gas panel: add support for MKS PR4000B controller |
| [#4239](https://github.com/ISISComputingGroup/IBEX/issues/4239) | Patch | IBEX GUI: fix increasing memory usage when repeatedly editing configurations |
| [#4636](https://github.com/ISISComputingGroup/IBEX/issues/4636) | Patch | Twincat IOC now has standard prefixes for PVs |
| [#4335](https://github.com/ISISComputingGroup/IBEX/issues/4335) | Minor | IBEX GUI: Added a button to collapse and expand the perspective switcher sidebar to make more space |

Change Types: 

* Major - Backward compatible breaking change
* Minor - Change in API/functionality
* Patch - Bug fix no change in functionality
