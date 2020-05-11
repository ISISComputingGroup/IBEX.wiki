These changes in software but still on a branch. Once they have been reviewed and merged these tickets will be put on the [Release Notes Master page](ReleaseNotes_Master)

## Update Information

## Summary of all changes

| Ticket | Type  | Change |
| ------ | ----  | ------------- |
| [#3243](https://github.com/ISISComputingGroup/IBEX/issues/3243) | Minor | Web Dashboard: flag an error if instrument time and webserver time are different |
| [#3404](https://github.com/ISISComputingGroup/IBEX/issues/3404) | Minor | Added IOC to display Status of the Kicker PSU |
| [#4303](https://github.com/ISISComputingGroup/IBEX/issues/4303) | Minor | Added support for CRISP coarse jaws |
| [#4861](https://github.com/ISISComputingGroup/IBEX/issues/4861) | Minor | Auto deploy isisicp on build servers. |
| [#4934](https://github.com/ISISComputingGroup/IBEX/issues/4934) | Minor | IBEX can now save load config with characters longer than 60 characters
| [#5173](https://github.com/ISISComputingGroup/IBEX/issues/5173) | Minor | Support latest Visual Studio version
| [#5141](https://github.com/ISISComputingGroup/IBEX/issues/5141) | Minor | Add the ability to prevent a run from beginning by setting begin_precmd with a function that returns a string explaining why not to begin the run
| [#4948](https://github.com/ISISComputingGroup/IBEX/issues/4948) | Minor | Bring IOC for DMA4500M up to ISIS standards and add tests |
| [#5209](https://github.com/ISISComputingGroup/IBEX/issues/5209) | Minor | Script Checker: improve support for Python assignments |
| [#5214](https://github.com/ISISComputingGroup/IBEX/issues/5214) | Minor | Script Checker: make shared instrument scripts lintable |
| [#5207](https://github.com/ISISComputingGroup/IBEX/issues/5207) | Patch | Run Control: rename SUSPEND_ON_INVALID PV to SOI |
| [#5146](https://github.com/ISISComputingGroup/IBEX/issues/5146) | Minor | Nicos current script window auto-scrolls to highlighted line
| [#5146](https://github.com/ISISComputingGroup/IBEX/issues/5146) | Minor | Current line highlighting: auto-scroll
| [#5275](https://github.com/ISISComputingGroup/IBEX/issues/5275) | Minor | Upgrade script: automatically rename updated PVs in synoptic config files
| [#5380](https://github.com/ISISComputingGroup/IBEX/issues/5380) | Minor | Genie python now warns you if you're using cset to wait and you could be waiting for ever.
| [#5268](https://github.com/ISISComputingGroup/IBEX/issues/5268) | Minor | Allow disabling Danfysik PSU auto on/off settings
| [#5210](https://github.com/ISISComputingGroup/IBEX/issues/5210) | Patch | Improve the performance of the linter when repeatedly calling `g.load_script()`
| [#5314](https://github.com/ISISComputingGroup/IBEX/issues/5314) | Minor | Indicate on RIKEN front-end when there is a connection problem with the DAQmx
| [#4555](https://github.com/ISISComputingGroup/IBEX/issues/4555) | Minor | Added support for SANS2D FINS vacuum PLC
| [#5378](https://github.com/ISISComputingGroup/IBEX/issues/5378) | Minor | Added CRISP FLIPPER IOC, Emulator, tests, and OPI
| [#5381](https://github.com/ISISComputingGroup/IBEX/issues/5381) | Minor | Fixed lua scripting bug occurring in IOCs for Beckhoff and oercone
| [#5431](https://github.com/ISISComputingGroup/IBEX/issues/5431) | Minor | genie_python: cset has been tidied up internally and no longer queries blockserver for blocknames, meaning there is less to go wrong and potentially giving a speed increase

Change Types: 

* Major - Backward compatible breaking change
* Minor - Change in API/functionality
* Patch - Bug fix no change in functionality
