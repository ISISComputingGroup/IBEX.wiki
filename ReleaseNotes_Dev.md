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
| [#4619](https://github.com/ISISComputingGroup/IBEX/issues/4624) | Minor | IBEX GUI: Added coloured border around PVs in the synoptic to indicate alarms |
| [#4190](https://github.com/ISISComputingGroup/IBEX/issues/4190) | Minor | Reflectometry: beamline message PV changed from string to char array, increasing max message length |
| [#4647](https://github.com/ISISComputingGroup/IBEX/issues/4647) | Patch | IBEX GUI: Fixed bug with reordering blocks in groups |
| [#4303](https://github.com/ISISComputingGroup/IBEX/issues/4303) | Minor | Added support for CRISP coarse jaws |
| [#4623](https://github.com/ISISComputingGroup/IBEX/issues/4623) | Minor | Fixed some issues with the Attocube when power cycling |
| [#4668](https://github.com/ISISComputingGroup/IBEX/issues/4668) | Patch | Make OPIs which rely on embedded scripts open significantly faster |
| [#4774](https://github.com/ISISComputingGroup/IBEX/issues/4774) | Minor | IBEX GUI: Included tests for blocks |
| [#3906](https://github.com/ISISComputingGroup/IBEX/issues/3906) | Minor | Reflectometry: Improved beamline tests |
| [#4797](https://github.com/ISISComputingGroup/IBEX/issues/4797) | Minor | Added PV for information on all Low Interesting PVs |
| [#4452](https://github.com/ISISComputingGroup/IBEX/issues/4452) | Minor | IPS and ITC503: Send remote and unlocked before write commands so scientists don't have to set it manually. IPS: Warns user in OPI of a clamped state |
| [#4288](https://github.com/ISISComputingGroup/IBEX/issues/4288) | Minor | Partial conversion of the oercone ioc to a lua boot script |
| [#4655](https://github.com/ISISComputingGroup/IBEX/issues/4655) | Minor | Added config checker tests that check how many non interesting PVs have a block on them in any component/configuration of an instrument. |
| [#4497](https://github.com/ISISComputingGroup/IBEX/issues/4497) | Minor | Genie python waitfor no longer aborts under channel access, prints information to the user when necessary |
| [#4550](https://github.com/ISISComputingGroup/IBEX/issues/4550) | Minor | Warning when searching to and from dates if to and from inputs are in wrong order |
| [#4755](https://github.com/ISISComputingGroup/IBEX/issues/4755) | Minor | Added week view in the IBEX GUI Beam log |
| [#4419](https://github.com/ISISComputingGroup/IBEX/issues/4419) | Minor | Split user/developer python. Developer python is now Python 3, and is used by the database server. |

Change Types: 

* Major - Backward compatible breaking change
* Minor - Change in API/functionality
* Patch - Bug fix no change in functionality
