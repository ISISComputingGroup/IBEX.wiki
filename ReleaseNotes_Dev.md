These changes in software but still on a branch. Once they have been reviewed and merged these tickets will be put on the [Release Notes Master page](ReleaseNotes_Master).

## Update Information

## Summary of all changes

| Ticket | Type  | Change | Highlight or Breaking change text
| ------ | ----  | ------------- | ---------
| [#3243](https://github.com/ISISComputingGroup/IBEX/issues/3243) | Minor | Web Dashboard: flag an error if instrument time and webserver time are different | |
| [#3404](https://github.com/ISISComputingGroup/IBEX/issues/3404) | Minor | Added IOC to display Status of the Kicker PSU | |
| [#4861](https://github.com/ISISComputingGroup/IBEX/issues/4861) | Minor | Auto deploy isisicp on build servers. | |
| [#3928](https://github.com/ISISComputingGroup/IBEX/issues/3928) | Minor | The ICP is now automatically updated when the general IBEX system is updated |
| [#5537](https://github.com/ISISComputingGroup/IBEX/issues/5537) | Minor | Datastreaming: Update BlockServerToKafka to push updated forwarder configuration |
| [#5527](https://github.com/ISISComputingGroup/IBEX/issues/5527) | Minor | Set IP addresses in the galil crates |
| [#4711](https://github.com/ISISComputingGroup/IBEX/issues/4711) | Minor | Improved separator stability value clarity (stable/unstable vs 1/0), removed EGU field |
| [#5626](https://github.com/ISISComputingGroup/IBEX/issues/5626) | Minor | Motion inhibit based on CAENs being powered |
| [#5625](https://github.com/ISISComputingGroup/IBEX/issues/5625) | Minor | Motor disconnected Scraper Aperture fixed, Pillar OPI in Vacuum Tank unit changed from mm to degree, Vacuum status on Scraper Aperture removed, All the apertures and guides fits into the OPI without scrolling, minor typos fixed SANS2D Opi |
| [#3184](https://github.com/ISISComputingGroup/IBEX/issues/3184) | Minor | IBEX user manual: provide link to github from GUI  |
| [#1929](https://github.com/ISISComputingGroup/IBEX/issues/1929) | Minor | Added checks for synoptic component types, icons and thumbnails + new types and icons/thumbnails, fixed existing|
| [#5583](https://github.com/ISISComputingGroup/IBEX/issues/5583)   | Patch | Background Plot: Only open from within GUI | Requires changing code in EMU in `inst_instName.py`. Follow as suggested in [#5583](https://github.com/ISISComputingGroup/IBEX/issues/5583).
| [#5744](https://github.com/ISISComputingGroup/IBEX/issues/5744) | Minor | When calculating current position the motors are moving flag is set to true. This means that `waitfor_move` waiting until the value returned is correct and so will now work in scans no matter how long the calculation takes.  |
| [#3185](https://github.com/ISISComputingGroup/IBEX/issues/3185) | Minor | Add ability to reset and resend setpoints to kepco on start of IOC |
| [#4915](https://github.com/ISISComputingGroup/IBEX/issues/4915) | Minor | New CAENv895 IOC |
| [#5846](https://github.com/ISISComputingGroup/IBEX/issues/5846) | Patch | Fix MetcutyiTC build on linux |
| [#5852](https://github.com/ISISComputingGroup/IBEX/issues/5852) | Minor | Journal parser sends to MS Teams as well as slack |
| [#5836](https://github.com/ISISComputingGroup/IBEX/issues/5836) | Minor | Commission SANS2D guides/apertures into IBEX |
| [#5627](https://github.com/ISISComputingGroup/IBEX/issues/5627) | Minor | Restrict instrument list per scientific group | [How to make instrument available from the GUI](https://github.com/ISISComputingGroup/ibex_developers_manual/wiki/Making-an-Instrument-Available-from-the-GUI#restricting-the-gui-to-switching-to-a-reduced-set-of-instruments) |
| [#5781](https://github.com/ISISComputingGroup/IBEX/issues/5781) | Minor | Add option to reapply mode inits on move all in refl server |
| [#4987](https://github.com/ISISComputingGroup/IBEX/issues/4987) | Minor | Add component/setup for HRPD in situ dsc experiment |
| [#5544](https://github.com/ISISComputingGroup/IBEX/issues/5544) | Minor | Add new CAEN IOC that can monitor additional parameters |
| [#5847](https://github.com/ISISComputingGroup/IBEX/issues/5847) | Minor | MCR News on Microsoft Teams |
| [#5896](https://github.com/ISISComputingGroup/IBEX/issues/5896) | Minor | Added long axis support for reflectometry on INTER |
| [#5098](https://github.com/ISISComputingGroup/IBEX/issues/5098) | Minor | Metrolab PT2025 Teslameter IOC & OPI |
| [#5863](https://github.com/ISISComputingGroup/IBEX/issues/5863) | Patch | Improved reliability of `g.change_users` |
| [#5664](https://github.com/ISISComputingGroup/IBEX/issues/5664) | Minor | Create Details Tab for HTS magnet OPI |
| [#5584](https://github.com/ISISComputingGroup/IBEX/issues/5584) | Major | Dependency Update |
| [#4334](https://github.com/ISISComputingGroup/IBEX/issues/4334) | Minor | Removed limit on the length of configuration/component descriptions. |
| [#4019](https://github.com/ISISComputingGroup/IBEX/issues/4019) | Minor | GUI: Block units now update correctly | Probably worth highlighting, been requested a number of times (see ticket) |
| [#5966](https://github.com/ISISComputingGroup/IBEX/issues/5966) | Minor | Change labels of script generator adding action buttons and add insert action button |

Change Types: 

* Major - Backward compatible breaking change
* Minor - Change in API/functionality
* Patch - Bug fix no change in functionality
