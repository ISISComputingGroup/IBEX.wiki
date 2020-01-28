These changes in software but still on a branch. Once they have been reviewed and merged these tickets will be put on the [Release Notes Master page](ReleaseNotes_Master)

## Update Information

As of [#4112](https://github.com/ISISComputingGroup/IBEX/issues/4112) GEM will need the `jaws.cmd` updated in `C:\Instrument\settings` to that in `EPICS\support\motorExtensions`.

When deploying [#3562](https://github.com/ISISComputingGroup/IBEX/issues/3562), ask the scientists whether they would like any customisation of their GUI banner (PV displays, new buttons, button size/colour). With [#2442](https://github.com/ISISComputingGroup/IBEX/issues/2442) instrument-specific records can be defined which could be used for buttons.

## Summary of all changes

| Ticket | Type  | Change |
| ------ | ----  | ------------- |
| [#3243](https://github.com/ISISComputingGroup/IBEX/issues/3243) | Minor | Web Dashboard: flag an error if instrument time and webserver time are different |
| [#3404](https://github.com/ISISComputingGroup/IBEX/issues/3404) | Minor | Added IOC to display Status of the Kicker PSU |
| [#4303](https://github.com/ISISComputingGroup/IBEX/issues/4303) | Minor | Added support for CRISP coarse jaws |
| [#4861](https://github.com/ISISComputingGroup/IBEX/issues/4861) | Minor | Auto deploy isisicp on build servers. |
| [#3897](https://github.com/ISISComputingGroup/IBEX/issues/3897) | Minor | Autosave and restore incoming beam paths in disable mode |
| [#4036](https://github.com/ISISComputingGroup/IBEX/issues/4036) | Minor | Move web dashboard machine to latest Windows version |
| [#4992](https://github.com/ISISComputingGroup/IBEX/issues/4992) | Minor | Genie Python console now shows exceptions if it can not change the number of periods or the period number. Also added system tests for change_period and change_num_soft_periods. |
| [#4934](https://github.com/ISISComputingGroup/IBEX/issues/4934) | Minor | IBEX can now save load config with characters longer than 60 characters
| [#5030](https://github.com/ISISComputingGroup/IBEX/issues/5030) | Minor | Loading config after saving it from `Edit configuration` window
| [#5106](https://github.com/ISISComputingGroup/IBEX/issues/5106) | Minor | Matplotlib window too small now fixed

Change Types: 

* Major - Backward compatible breaking change
* Minor - Change in API/functionality
* Patch - Bug fix no change in functionality
