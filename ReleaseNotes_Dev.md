These changes in software but still on a branch. Once they have been reviewed and merged these tickets will be put on the [Release Notes Master page](ReleaseNotes_Master)

## Update Information

## Summary of all changes

| Ticket | Type  | Change |
| ------ | ----  | ------------- |
| [#3243](https://github.com/ISISComputingGroup/IBEX/issues/3243) | Minor | Web Dashboard: flag an error if instrument time and webserver time are different |
| [#3404](https://github.com/ISISComputingGroup/IBEX/issues/3404) | Minor | Added IOC to display Status of the Kicker PSU |
| [#4303](https://github.com/ISISComputingGroup/IBEX/issues/4303) | Minor | Added support for CRISP coarse jaws |
| [#4861](https://github.com/ISISComputingGroup/IBEX/issues/4861) | Minor | Auto deploy isisicp on build servers. |
| [#3897](https://github.com/ISISComputingGroup/IBEX/issues/3897) | Minor | Autosave and restore incoming beam paths in disable mode |
| [#4934](https://github.com/ISISComputingGroup/IBEX/issues/4934) | Minor | IBEX can now save load config with characters longer than 60 characters
| [#5173](https://github.com/ISISComputingGroup/IBEX/issues/5173) | Minor | Support latest Visual Studio version
| [#5141](https://github.com/ISISComputingGroup/IBEX/issues/5141) | Minor | Add the ability to prevent a run from beginning by setting begin_precmd with a function that returns a string explaining why not to begin the run
| [#5057](https://github.com/ISISComputingGroup/IBEX/issues/5057) | Minor | Added a simple queued state machine to IOC for SMS series PSU |
| [#4948](https://github.com/ISISComputingGroup/IBEX/issues/4948) | Minor | Bring IOC for DMA4500M up to ISIS standards and add tests |
| [#5209](https://github.com/ISISComputingGroup/IBEX/issues/5209) | Minor | Script Checker: improve support for Python assignments |
| [#5214](https://github.com/ISISComputingGroup/IBEX/issues/5214) | Minor | Script Checker: make shared instrument scripts lintable |
| [#5207](https://github.com/ISISComputingGroup/IBEX/issues/5207) | Patch | Run Control: rename SUSPEND_ON_INVALID PV to SOI |
| [#4287](https://github.com/ISISComputingGroup/IBEX/issues/4287) | Minor | Added error checking and recovery on rotating sample changer |
| [#4732](https://github.com/ISISComputingGroup/IBEX/issues/4732) | Minor | GEM Jaws OPI aspect ratio fix plus limit of travel indicators
| [#5146](https://github.com/ISISComputingGroup/IBEX/issues/5146) | Minor | Nicos current script window auto-scrolls to highlighted line
| [#5190](https://github.com/ISISComputingGroup/IBEX/issues/5190) | Minor | Zero Field Controller: change STABILITY PV to AT_SETPOINT
| [#5146](https://github.com/ISISComputingGroup/IBEX/issues/5146) | Minor | Current line highlighting: auto-scroll
| [#5334](https://github.com/ISISComputingGroup/IBEX/issues/5334) | Minor | Cap the maximum number of threads used by genie_python while waiting for a caput in the channel wrapper used in pycaspy IOCs e.g. the blockserver, reflectometry ioc
| [#4958](https://github.com/ISISComputingGroup/IBEX/issues/4958) | Minor | Allow values of less than 1E-4 to be entered for block deadbands and allows scientific notation to be used.
| [#5275](https://github.com/ISISComputingGroup/IBEX/issues/5275) | Minor | Upgrade script: automatically rename updated PVs in synoptic config files
| [#4309](https://github.com/ISISComputingGroup/IBEX/issues/4309) | Minor | Reflectometry: Allow multiple out of beam positions per component

Change Types: 

* Major - Backward compatible breaking change
* Minor - Change in API/functionality
* Patch - Bug fix no change in functionality
