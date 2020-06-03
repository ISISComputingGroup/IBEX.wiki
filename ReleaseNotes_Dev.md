These changes in software but still on a branch. Once they have been reviewed and merged these tickets will be put on the [Release Notes Master page](ReleaseNotes_Master).

## Update Information

## Summary of all changes

| Ticket | Type  | Change | Highlight or Breaking change text
| ------ | ----  | ------------- | ---------
| [#3243](https://github.com/ISISComputingGroup/IBEX/issues/3243) | Minor | Web Dashboard: flag an error if instrument time and webserver time are different | |
| [#3404](https://github.com/ISISComputingGroup/IBEX/issues/3404) | Minor | Added IOC to display Status of the Kicker PSU | |
| [#4303](https://github.com/ISISComputingGroup/IBEX/issues/4303) | Minor | Added support for CRISP coarse jaws | |
| [#4861](https://github.com/ISISComputingGroup/IBEX/issues/4861) | Minor | Auto deploy isisicp on build servers. | |
| [#4934](https://github.com/ISISComputingGroup/IBEX/issues/4934) | Minor | IBEX can now save load config with characters longer than 60 characters |
| [#5173](https://github.com/ISISComputingGroup/IBEX/issues/5173) | Minor | Support latest Visual Studio version |
| [#4948](https://github.com/ISISComputingGroup/IBEX/issues/4948) | Minor | Bring IOC for DMA4500M up to ISIS standards and add tests | |
| [#5209](https://github.com/ISISComputingGroup/IBEX/issues/5209) | Minor | Script Checker: improve support for Python assignments | |
| [#5214](https://github.com/ISISComputingGroup/IBEX/issues/5214) | Minor | Script Checker: make shared instrument scripts lintable | |
| [#5207](https://github.com/ISISComputingGroup/IBEX/issues/5207) | Patch | Run Control: rename SUSPEND_ON_INVALID PV to SOI | |
| [#5146](https://github.com/ISISComputingGroup/IBEX/issues/5146) | Minor | Nicos current script window auto-scrolls to highlighted line |
| [#5146](https://github.com/ISISComputingGroup/IBEX/issues/5146) | Minor | Current line highlighting: auto-scroll |
| [#5275](https://github.com/ISISComputingGroup/IBEX/issues/5275) | Minor | Upgrade script: automatically rename updated PVs in synoptic config files |
| [#5380](https://github.com/ISISComputingGroup/IBEX/issues/5380) | Minor | Genie python now warns you if you're using cset to wait and you could be waiting for ever. |
| [#5378](https://github.com/ISISComputingGroup/IBEX/issues/5378) | Minor | Added CRISP FLIPPER IOC, Emulator, tests, and OPI |
| [#5348](https://github.com/ISISComputingGroup/IBEX/issues/5348) | Minor | Script generator: Can now overwrite as well as append parameters from a data file |
| [#4136](https://github.com/ISISComputingGroup/IBEX/issues/4136) | Minor | Removed the block cache. This required a number of changes to how cget/cshow work which should have resulted in a speed up |
| [#5451](https://github.com/ISISComputingGroup/IBEX/issues/5451) | Major | Remove the dummy argument from `g.load_script`. | This will cause an error message if an old GUI runs with a new `genie_python`. It will break any user scripts where you have called `load_script` with more than one argument in a positional way. e.g. `g.load_script("my_script.py", None, False, True)` will be broken. `g.load_script("my_script.py")` and `g.load_script("my_script.py", check_script=False, warnings_as_error=True)` will both be fine.


Change Types: 

* Major - Backward compatible breaking change
* Minor - Change in API/functionality
* Patch - Bug fix no change in functionality
