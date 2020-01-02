These changes in software but still on a branch. Once they have been reviewed and merged these tickets will be put on the [Release Notes Master page](ReleaseNotes_Master)

## Update Information

As of [#4112](https://github.com/ISISComputingGroup/IBEX/issues/4112) GEM will need the `jaws.cmd` updated in `C:\Instrument\settings` to that in `EPICS\support\motorExtensions`.

When deploying [#3562](https://github.com/ISISComputingGroup/IBEX/issues/3562), ask the scientists whether they would like any customisation of their GUI banner (PV displays, new buttons, button size/colour). With [#2442](https://github.com/ISISComputingGroup/IBEX/issues/2442) instrument-specific records can be defined which could be used for buttons.

## Summary of all changes

| Ticket | Type  | Change |
| ------ | ----  | ------------- |
| [#3243](https://github.com/ISISComputingGroup/IBEX/issues/3243) | Minor | Web Dashboard: flag an error if instrument time and webserver time are different |
| [#3404](https://github.com/ISISComputingGroup/IBEX/issues/3404) | Minor | Added IOC to display Status of the Kicker PSU |
| [#2442](https://github.com/ISISComputingGroup/IBEX/issues/2442) | Minor | INSTETC loads custom_records.db in the configurations directory for defining instrument-specific records |
| [#4619](https://github.com/ISISComputingGroup/IBEX/issues/4624) | Minor | IBEX GUI: Added coloured border around PVs in the synoptic to indicate alarms |
| [#4190](https://github.com/ISISComputingGroup/IBEX/issues/4190) | Minor | Reflectometry: beamline message PV changed from string to char array, increasing max message length |
| [#4647](https://github.com/ISISComputingGroup/IBEX/issues/4647) | Patch | IBEX GUI: Fixed bug with reordering blocks in groups |
| [#4303](https://github.com/ISISComputingGroup/IBEX/issues/4303) | Minor | Added support for CRISP coarse jaws |
| [#4623](https://github.com/ISISComputingGroup/IBEX/issues/4623) | Minor | Fixed some issues with the Attocube when power cycling |
| [#4774](https://github.com/ISISComputingGroup/IBEX/issues/4774) | Minor | IBEX GUI: Included tests for blocks |
| [#3906](https://github.com/ISISComputingGroup/IBEX/issues/3906) | Minor | Reflectometry: Improved beamline tests |
| [#4288](https://github.com/ISISComputingGroup/IBEX/issues/4288) | Minor | Partial conversion of the oercone ioc to a lua boot script |
| [#4861](https://github.com/ISISComputingGroup/IBEX/issues/4861) | Minor | Auto deploy isisicp on build servers. |
| [#3892](https://github.com/ISISComputingGroup/IBEX/issues/3892) | Minor | Reflectometry parameters reflect alarms of underlying motors. |
| [#4910](https://github.com/ISISComputingGroup/IBEX/issues/4910) | Minor | Script Generator: Bundle python with GUI |
| [#4703](https://github.com/ISISComputingGroup/IBEX/issues/4703) | Minor | When a block goes into alarm run control now stops data collection if last-known-good-value was within run control limits, else it is suspended. cget returns alarm status of block/pv and prints a warning if in alarm. cshow now prints alarm. Web dashboard blocks display INVALID/LINK_ALARM with link to explanation. GUI now displays invalid blocks with a purple border and the text is "invalid". In an OPI a readback field displays last know good value and has a purple border. Hovering over a readback field will now also display the alarm status. |
| [#4975](https://github.com/ISISComputingGroup/IBEX/issues/4975) | Minor | Reflectometry: PV Wrapper sets a minimum motor velocity to prevent stalling. |
| [#4913](https://github.com/ISISComputingGroup/IBEX/issues/4913) | Minor | Specific muon begin and end commands |
| [#4168](https://github.com/ISISComputingGroup/IBEX/issues/4168) | Minor | Script generator now checks if parameters are valid and displays to the user if not. Structure also created for script generation in java classes |
| [#3904](https://github.com/ISISComputingGroup/IBEX/issues/3904) | Minor | Add put log to Reflectometry IOC. |
| [#5009](https://github.com/ISISComputingGroup/IBEX/issues/5009) | Minor | Add LVDCOM IOC for muon jaws. |
| [#4168](https://github.com/ISISComputingGroup/IBEX/issues/4168) | Minor | Script generator is now able to generate python scripts for use in the scripting window |
| [#4895](https://github.com/ISISComputingGroup/IBEX/issues/4896) | Minor | Genie Python now py2/3 compatible |


Change Types: 

* Major - Backward compatible breaking change
* Minor - Change in API/functionality
* Patch - Bug fix no change in functionality
