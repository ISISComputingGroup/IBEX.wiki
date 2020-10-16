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
| [#4573](https://github.com/ISISComputingGroup/IBEX/issues/4573) | Major | Added the ability to set motion set points for >2 dimensions and so implemented preset positions for the SANS2D waveguides and apertures. Required major re-write of motion set points in general. | Requires changes to anywhere motionSetPoints are currently used, see [wiki](https://github.com/ISISComputingGroup/ibex_developers_manual/wiki/Motion-Set-points#upgrading-from-720)
| [#3185](https://github.com/ISISComputingGroup/IBEX/issues/3185) | Minor | Add ability to reset and resend setpoints to kepco on start of IOC |
| [#4915](https://github.com/ISISComputingGroup/IBEX/issues/4915) | Minor | New CAENv895 IOC |
| [#5410](https://github.com/ISISComputingGroup/IBEX/issues/5410) | Minor | Allow users to define python functions against user button PVs and hence run a script from an OPI. | Highlight, this has been requested multiple times.
| [#5546](https://github.com/ISISComputingGroup/IBEX/issues/5546) | Minor | Added support for the little blue cryostat | Macros on POLREF will need to be updated `FULL_` has become `SPC_`.

Change Types: 

* Major - Backward compatible breaking change
* Minor - Change in API/functionality
* Patch - Bug fix no change in functionality
