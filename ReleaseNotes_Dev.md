These changes in software but still on a branch. Once they have been reviewed and merged these tickets will be put on the [Release Notes Master page](ReleaseNotes_Master).

## Update Information

## Summary of all changes

| Ticket | Type  | Change | Highlight or Breaking change text
| ------ | ----  | ------------- | ---------
| [#3243](https://github.com/ISISComputingGroup/IBEX/issues/3243) | Minor | Web Dashboard: flag an error if instrument time and webserver time are different | |
| [#3404](https://github.com/ISISComputingGroup/IBEX/issues/3404) | Minor | Added IOC to display Status of the Kicker PSU | |
| [#4861](https://github.com/ISISComputingGroup/IBEX/issues/4861) | Minor | Auto deploy isisicp on build servers. | |
| [#5412](https://github.com/ISISComputingGroup/IBEX/issues/5412) | Minor | Added tests to confirm that Danfysik retains settings after IOC restart |
| [#3928](https://github.com/ISISComputingGroup/IBEX/issues/3928) | Minor | The ICP is now automatically updated when the general IBEX system is updated |
| [#5537](https://github.com/ISISComputingGroup/IBEX/issues/5537) | Minor | Datastreaming: Update BlockServerToKafka to push updated forwarder configuration |
| [#5527](https://github.com/ISISComputingGroup/IBEX/issues/5527) | Minor | Set IP addresses in the galil crates |
| [#5591](https://github.com/ISISComputingGroup/IBEX/issues/5591) | Minor | Update python scripting path so it only using python3 |
| [#5062](https://github.com/ISISComputingGroup/IBEX/issues/5062) | Minor | Hide load config warning message when no protected config |
| [#5620](https://github.com/ISISComputingGroup/IBEX/issues/5620) | Minor | Added block units to genie python cget |
| [#4711](https://github.com/ISISComputingGroup/IBEX/issues/4711) | Minor | Improved separator stability value clarity (stable/unstable vs 1/0), removed EGU field |
| [#5626](https://github.com/ISISComputingGroup/IBEX/issues/5626) | Minor | Motion inhibit based on CAENs being powered |
| [#5625](https://github.com/ISISComputingGroup/IBEX/issues/5625) | Minor | Motor disconnected Scraper Aperture fixed, Pillar OPI in Vacuum Tank unit changed from mm to degree, Vacuum status on Scraper Aperture removed, All the apertures and guides fits into the OPI without scrolling, minor typos fixed SANS2D Opi |
| [#3184](https://github.com/ISISComputingGroup/IBEX/issues/3184) | Minor | IBEX user manual: provide link to github from GUI  |
| [#1929](https://github.com/ISISComputingGroup/IBEX/issues/1929) | Minor | Added checks for synoptic component types, icons and thumbnails + new types and icons/thumbnails, fixed existing|
| [#5583](https://github.com/ISISComputingGroup/IBEX/issues/5583)   | Patch | Background Plot: Only open from within GUI | Requires changing code in EMU in `inst_instName.py`. Follow as suggested in [#5583](https://github.com/ISISComputingGroup/IBEX/issues/5583).
| [#5744](https://github.com/ISISComputingGroup/IBEX/issues/5744) | Minor | When calculating current position the motors are moving flag is set to true. This means that `waitfor_move` waiting until the value returned is correct and so will now work in scans no matter how long the calculation takes.  |
| [#3185](https://github.com/ISISComputingGroup/IBEX/issues/3185) | Minor | Add ability to reset and resend setpoints to kepco on start of IOC |
| [#4915](https://github.com/ISISComputingGroup/IBEX/issues/4915) | Minor | New CAENv895 IOC |
| [#5661](https://github.com/ISISComputingGroup/IBEX/issues/5661) | Minor | Added ability to ramp the current in a KEPCO  | Note that when deploying for the HTS magnet you should set the MAX_CURRENT macro to 217A 
| [#5846](https://github.com/ISISComputingGroup/IBEX/issues/5846) | Patch | Fix MetcutyiTC build on linux |
| [#5662](https://github.com/ISISComputingGroup/IBEX/issues/5662) | Minor | Added ability to set field on a KEPCO and it to use a look up table for the current to set. Required for the HTS |
| [#5852](https://github.com/ISISComputingGroup/IBEX/issues/5852) | Minor | Journal parser sends to MS Teams as well as slack |
| [#5836](https://github.com/ISISComputingGroup/IBEX/issues/5836) | Minor | Commission SANS2D guides/apertures into IBEX |
| [#5627](https://github.com/ISISComputingGroup/IBEX/issues/5627) | Minor | Restrict instrument list per scientific group | [How to make instrument available from the GUI](https://github.com/ISISComputingGroup/ibex_developers_manual/wiki/Making-an-Instrument-Available-from-the-GUI#restricting-the-gui-to-switching-to-a-reduced-set-of-instruments) |
| [#5688](https://github.com/ISISComputingGroup/IBEX/issues/5688) | Minor | Add IOC to control Newport XPS for Larmor |
| [#5781](https://github.com/ISISComputingGroup/IBEX/issues/5781) | Minor | Add option to reapply mode inits on move all in refl server |

Change Types: 

* Major - Backward compatible breaking change
* Minor - Change in API/functionality
* Patch - Bug fix no change in functionality
