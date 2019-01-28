
# Changes in software but still on a branch

## Summary of all changes

| Ticket | Type  | Change |
| ------ | ----  | ------------- |
| [#3890](https://github.com/ISISComputingGroup/IBEX/issues/3890) | Minor | Disable mode added to unlink components |
| [#3889](https://github.com/ISISComputingGroup/IBEX/issues/3889) | Minor | Place components in and out of the beam in the reflectometry server |
| [#3243](https://github.com/ISISComputingGroup/IBEX/issues/3243) | Minor | Web Dashboard: flag an error if instrument time and webserver time are different |
| [#651](https://github.com/ISISComputingGroup/IBEX/issues/651) | Minor | HIFI Cryomag IOC/emulator/OPI/tests |
| [#3134](https://github.com/ISISComputingGroup/IBEX/issues/3134) | Minor | Fix potential issues possibly leading to an accidental ramp. |
| [#2994](https://github.com/ISISComputingGroup/IBEX/issues/2994) | Minor | Calculate temperature and drift values for Keithley 2700 IOC |
| [#3404](https://github.com/ISISComputingGroup/IBEX/issues/3404) | Minor | Added IOC to display Status of the Kicker PSU |
| [#3533](https://github.com/ISISComputingGroup/IBEX/issues/3533) | Minor | Add reflectometry server to IBEX |
| [#3466](https://github.com/ISISComputingGroup/IBEX/issues/3466) | Major | Reflectometry beamline now configures using a python script in root config directory |
| [#3586](https://github.com/ISISComputingGroup/IBEX/issues/3586) | Minor | Reflectometry server appears to start and stop, with parameters that are interesting and archived |
| [#2669](https://github.com/ISISComputingGroup/IBEX/issues/2669) | Major | Centralised the way data is pushed to the instrument experiment users database. |
|[#3605](https://github.com/ISISComputingGroup/ibex_gui/pull/839)|Minor| IOC: Changed auto-start/restart to default to true. |
|[#3605](https://github.com/ISISComputingGroup/ibex_gui/pull/839)| Minor | IOC's auto-start/restart when added to a configuration. |
|[#3172](https://github.com/ISISComputingGroup/IBEX/issues/3172)| Minor | Add heartbeat to remaining XYGraphs  |
|[#3740](https://github.com/ISISComputingGroup/IBEX/issues/3740)| Minor | Add support for Astrium Choppers |
|[#3923](https://github.com/ISISComputingGroup/IBEX/issues/3923)| Minor | Added IOC for JASCO PU-4180 HPLC Pump |

Change Types: 

* Major - Backward compatible breaking change
* Minor - Change in API/functionality
* Patch - Bug fix no change in functionality

## Changes to make on specific instruments when releasing

### Do not add extra items to this list! Any new instructions must be part of the upgrade script (if they cannot be scripted, add a prompt into the upgrade script containing the instructions that someone needs to manually perform).

> - Ticket 2548: Inform instrument scientists that `genie_python` has been updated. In the latest version, type checking on blocks is more strict. Specifically, floats cannot be passed to enumerated record types. If they do, they'll get an error message `Expected int, got float`
> - Ticket 3077: Switch Iris sample changer configurations to use homing mode 3.

### All instruments

- Ticket 1197: At next instrument scientist meeting, ask whether they'd like to migrate to the new sample stack


# Changes merged into master

### Instrument Specific Changes
Changes made for a particular instrument

| Instrument| Ticket | Type  | Change |
| --------- | ------ | ------| ------------- |
| Muon FE |[#3409](https://github.com/ISISComputingGroup/IBEX/issues/3409) | Minor | Add Muon separator stability logic |
| LOQ | [#3623](https://github.com/ISISComputingGroup/IBEX/issues/3623) | Minor | Added motorExtension for the LOQ Aperture|
| LARMOR/SURF| [#3262](https://github.com/ISISComputingGroup/IBEX/issues/3262) | Minor | Added IOC and OPI for Knauer 1050 HPLC pump|
| LOQ | [#3622](https://github.com/ISISComputingGroup/IBEX/issues/3622) | Minor | LOQ Added IOC and OPI for Water Bath Valve|

### Features

| Ticket | Type  | Change |
| ------ | ------| ------------- |

### Devices

| Ticket | Type  | Change |
| ------ | ------| ------------- |
| [#3667](https://github.com/ISISComputingGroup/IBEX/issues/3667) | Minor | GENESYS address changed from float to integer.|
| [#3679](https://github.com/ISISComputingGroup/IBEX/issues/3679) | Minor | Better logging of transient errors for the Fermi Choppers|
| [#3776](https://github.com/ISISComputingGroup/IBEX/issues/3776) | Minor | Modifications to Mercury OPI |
| [#3621](https://github.com/ISISComputingGroup/IBEX/issues/3621) | Minor | Make Julabo communications more configurable to cope with different models. |
| [#2133](https://github.com/ISISComputingGroup/IBEX/issues/2133) | Minor | Eurotherm and Danfysik IOCs allow setting local calibration directory via macro |
| [#3386](https://github.com/ISISComputingGroup/IBEX/issues/3386) | Minor | Added IOC and OPI for Ocean Optics DH2000 shutter|
| [#3469](https://github.com/ISISComputingGroup/IBEX/issues/3469) | Minor | McLennan homing mode 3 changed, reapplies offset after home |
| [#3578](https://github.com/ISISComputingGroup/IBEX/issues/3578) | Minor |Added Alarm PV to Reflectometry IOC |
|[#3770](https://github.com/ISISComputingGroup/IBEX/issues/3770)| Minor | Eurotherm: Display when a reading is out of range for the calibration file |
| [#3476](https://github.com/ISISComputingGroup/IBEX/issues/3476) | Minor | IRIS: Add support for the Keithley 2001 digital multimeter.|

###  IBEX Client

| Ticket | Type  | Change |
| ------ | ----  | ------------- |
| [#3439](https://github.com/ISISComputingGroup/IBEX/issues/3439) | Minor | Replaced all IBEX GUI icons and icon licensing information |
| [#3641](https://github.com/ISISComputingGroup/IBEX/issues/3641) | Minor | Danfysik has a new Choice Button power and polarity toggle |
| [#3550](https://github.com/ISISComputingGroup/IBEX/issues/3550) | Minor | MK3 Chopper OPI now provides clearer indication of local/remote modes |
|[#3677](https://github.com/ISISComputingGroup/IBEX/issues/3677) | Minor | Allow scrolling of macros and PVs within IOC view for IOCs in a component when remote |
| [#3656](https://github.com/ISISComputingGroup/IBEX/issues/3656) | Minor | Jaws motion is now more clearly highlighted on the Jaws/Jaws Manager views. |
| [#3577](https://github.com/ISISComputingGroup/IBEX/issues/3577) | Minor | Added "in position" LEDs for each individual position on the Motion Set Points (few) OPI |
| [#3699](https://github.com/ISISComputingGroup/IBEX/issues/3699) | Minor | Convert Lakeshore 218 to new opi style.|
|[#3274](https://github.com/ISISComputingGroup/IBEX/issues/3274)| Minor | Edit scripts in script server queue |

### Interfaces

| Ticket | Type  | Change |
| ------ | ------| ------------- |

### Performance

| Ticket | Type  | Change |
| ------ | ------| ------------- |

### genie_python

| Ticket | Type  | Change |
| ------ | ------| ------------- |
| [#3335](https://github.com/ISISComputingGroup/IBEX/issues/3335) | Minor | Make cache thread safe (should mean alarm server restarts more consistently but it is hard to prove this) |
|[#3824](https://github.com/ISISComputingGroup/genie_python/pull/148)| Minor | Genie python: Users can now return the pv name for a given block |


### IBEX Server

| Ticket | Type  | Change |
| ------ | ------| ------------- |
| [#3580](https://github.com/ISISComputingGroup/IBEX/issues/3580) | Minor | Axis record preserves units from underlying motor record  |
|[#3829](https://github.com/ISISComputingGroup/IBEX/issues/3829)| Minor | Failed communication with danfysiks now causes alarm |

### Development & Deployment process

| Ticket | Type  | Change |
| ------ | ------| ------------- |
| [#3836](https://github.com/ISISComputingGroup/IBEX/issues/3836) | Minor | IOC system tests can use the latest clean build |
|[#2809](https://github.com/ISISComputingGroup/IBEX/issues/2809)| Patch| OPI Checker: Does not check tabbed containers correctly |
|[#3908](https://github.com/ISISComputingGroup/IBEX/issues/3908)| Minor | Inst Servers: Add test coverage |


### Other

| Ticket | Type  | Change |
| ------ | ------| ------------- |


Change Types: 

* Major - Backward compatible breaking change
* Minor - Change in API/functionality
* Patch - Bug fix no change in functionality

# Dependencies

what | version | where | last updated/checked
---- | ------- | ----- | --------------------
`git` | 2.19.1-64 | system | -
`MySQL` | 5.7.22 | system | 2018-06-01
`MySQL connector/j` | 5.1.46 | gui databases plugin and EPICS\ISIS\IocLogServer | 2018-06-01
`Java JRE` | 1.8.0 update 171 | system | 	2018-06-01
`ActiveMQ` | 5.15.4 | GUI, server | 2018-06-01
`EPICS` | 3.15.5 | server | 2018-06-01 (latest stable)
`joda-time` | 2.10 | GUI, sever | 2018-06-01
`commons-codec`  | 1.11  | GUI, sever | 2018-06-01
`log4j` | 2.3 | GUI | 2018-06-01
`jeromq` | 0.4.2 | GUI | 2018-06-01 0.4.3 is unreleased
`opal` | 1.0.0 | GUI | see ticket  #3270
`pydev` | ? (6.3.1 for E4) | GUI as target | out of date (7/3/2014 for e4)
`pydev` in E4 | 6.3.1 | GUI as target | 7/3/2014
`target platform` | various | GUI | not updated because getting E4 out
`genie_python` packages | various | genie_python\package_builder\build_python.bat | 9/2017
`genie_python_3` packages | various | genie_python\package_builder\build_python_3.bat and requirements.txt | 9/2017
`seq` epics support module | 2.1.21 | EPICS | out of date there is at least 2.2.5 | - 
`csm` epics support module | 4-3 | EPICS | out of date there is at least 4-4 | - 

# genie_python Dependencies
what | version | last updated/checked
---- | ------- | --------------------
`unittest-xml-reporting` | 2.2 | 2018-09-24