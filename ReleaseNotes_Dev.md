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
| [#4647](https://github.com/ISISComputingGroup/IBEX/issues/4647) | Patch | IBEX GUI: Fixed bug with reordering blocks in groups |
| [#4303](https://github.com/ISISComputingGroup/IBEX/issues/4303) | Minor | Added support for CRISP coarse jaws |
| [#4623](https://github.com/ISISComputingGroup/IBEX/issues/4623) | Minor | Fixed some issues with the Attocube when power cycling |
| [#4774](https://github.com/ISISComputingGroup/IBEX/issues/4774) | Minor | IBEX GUI: Included tests for blocks |
| [#4288](https://github.com/ISISComputingGroup/IBEX/issues/4288) | Minor | Partial conversion of the oercone ioc to a lua boot script |
| [#4861](https://github.com/ISISComputingGroup/IBEX/issues/4861) | Minor | Auto deploy isisicp on build servers. |
| [#4703](https://github.com/ISISComputingGroup/IBEX/issues/4703) | Minor | When a block goes into alarm run control now stops data collection if last-known-good-value was within run control limits, else it is suspended. cget returns alarm status of block/pv and prints a warning if in alarm. cshow now prints alarm. Web dashboard blocks display INVALID/LINK_ALARM with link to explanation. GUI now displays invalid blocks with a purple border and the text is "invalid". In an OPI a readback field displays last know good value and has a purple border. Hovering over a readback field will now also display the alarm status. |
| [#4168](https://github.com/ISISComputingGroup/IBEX/issues/4168) | Minor | Script generator is now able to generate python scripts for use in the scripting window |
| [#3897](https://github.com/ISISComputingGroup/IBEX/issues/3897) | Minor | Autosave and restore incoming beam paths in disable mode |
| [#4036](https://github.com/ISISComputingGroup/IBEX/issues/4036) | Minor | Move web dashboard machine to latest Windows version |
| [#4992](https://github.com/ISISComputingGroup/IBEX/issues/4992) | Minor | Genie Python console now shows exceptions if it can not change the number of periods or the period number. |
| [#4796](https://github.com/ISISComputingGroup/IBEX/issues/4796) | Minor | Minor changes to IBEX GUI to give the user feedback about whether they can currently save a configuration or not
| [#5042](https://github.com/ISISComputingGroup/IBEX/issues/5042) | Minor | Various minor improvements to Danfysik IOC & OPI
| [#4630](https://github.com/ISISComputingGroup/IBEX/issues/4630) | Minor | Genie python Script Checker Uses pylint to lint a script upon loading
| [#4934](https://github.com/ISISComputingGroup/IBEX/issues/4934) | Minor | IBEX can now save load config with characters longer than 60 characters
| [#5030](https://github.com/ISISComputingGroup/IBEX/issues/5030) | Minor | Loading config after saving it from `Edit configuration` window
| [#5102](https://github.com/ISISComputingGroup/IBEX/issues/5102) | Minor | Add `quiet` argument to `end()` command

Change Types: 

* Major - Backward compatible breaking change
* Minor - Change in API/functionality
* Patch - Bug fix no change in functionality
