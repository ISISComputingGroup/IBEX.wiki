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
| [#5457](https://github.com/ISISComputingGroup/IBEX/issues/5457) | Major | Remove some little used functions from genie_python | `set_title`, `set_script_dir`, `set_number_soft_periods`, `set_sample_par`, `set_beamline_par`, `set_period` removed in favour of `change_title`, `change_script_dir`, `change_number_soft_periods`, `change_sample_par`, `change_beamline_par`, `change_period` respectively. Removed `check_lowlimit_against_highlimit`, `get_absolute_path`, `is_absolute` and `get_instrument_py_name`. `get_instrument` and `set_messages_verbosity` moved into `g.adv.`. `send_tcpip` has been moved into the shared InstrumentScripts repository.

Change Types: 

* Major - Backward compatible breaking change
* Minor - Change in API/functionality
* Patch - Bug fix no change in functionality
