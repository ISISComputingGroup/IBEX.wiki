These changes in software but still on a branch. Once they have been reviewed and merged these tickets will be put on the [Release Notes Master page](ReleaseNotes_Master).

## Update Information

## Summary of all changes

| Ticket | Type  | Change | Highlight or Breaking change text
| ------ | ----  | ------------- | ---------
| [#3243](https://github.com/ISISComputingGroup/IBEX/issues/3243) | Minor | Web Dashboard: flag an error if instrument time and webserver time are different | |
| [#3404](https://github.com/ISISComputingGroup/IBEX/issues/3404) | Minor | Added IOC to display Status of the Kicker PSU | |
| [#4861](https://github.com/ISISComputingGroup/IBEX/issues/4861) | Minor | Auto deploy isisicp on build servers. | |
| [#5380](https://github.com/ISISComputingGroup/IBEX/issues/5380) | Minor | genie_python: Added an easy way to switch on/off simulation mode, see [here](https://github.com/ISISComputingGroup/ibex_user_manual/wiki/Simulating-Scripts) |
| [#1392](https://github.com/ISISComputingGroup/IBEX/issues/1392) | Minor | Mercury ITC: has been converted to a native EPICS driver. This improves the error reporting from the device as well as adding some missing options. The COM port and card locations for the mercury now need to be specified in the configuration (there is a new "system" tab to show which cards are currently present if you are unsure). |
| [#5412](https://github.com/ISISComputingGroup/IBEX/issues/5412) | Minor | Added tests to confirm that Danfysik retains settings after IOC restart |
| [#4594](https://github.com/ISISComputingGroup/IBEX/issues/4594) | Patch | Superlogics: allow disabling channels (for SANS2D detector temperatures) |
| [#3928](https://github.com/ISISComputingGroup/IBEX/issues/3928) | Minor | The ICP is now automatically updated when the general IBEX system is updated |
| [#5452](https://github.com/ISISComputingGroup/IBEX/issues/5452) | Minor | Add Macros to Reflectometry IOC |
| [#5537](https://github.com/ISISComputingGroup/IBEX/issues/5537) | Minor | Datastreaming: Update BlockServerToKafka to push updated forwarder configuration |

Change Types: 

* Major - Backward compatible breaking change
* Minor - Change in API/functionality
* Patch - Bug fix no change in functionality
