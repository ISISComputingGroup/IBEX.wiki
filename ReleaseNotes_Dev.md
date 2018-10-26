
# Changes in software but still on a branch

## Summary of all changes

| Ticket | Type  | Change |
| ------ | ----  | ------------- |
| [#3243](https://github.com/ISISComputingGroup/IBEX/issues/3243) | Minor | Web Dashboard: flag an error if instrument time and webserver time are different |
| [#651](https://github.com/ISISComputingGroup/IBEX/issues/651) | Minor | HIFI Cryomag IOC/emulator/OPI/tests |
| [#3134](https://github.com/ISISComputingGroup/IBEX/issues/3134) | Minor | Fix potential issues possibly leading to an accidental ramp. |
| [#2994](https://github.com/ISISComputingGroup/IBEX/issues/2994) | Minor | Calculate temperature and drift values for Keithley 2700 IOC |
| [#3404](https://github.com/ISISComputingGroup/IBEX/issues/3404) | Minor | Added IOC to display Status of the Kicker PSU |
| [#3533](https://github.com/ISISComputingGroup/IBEX/issues/3533) | Minor | Add reflectometry server to IBEX |
| [#3466](https://github.com/ISISComputingGroup/IBEX/issues/3466) | Major | Reflectometry beamline now configures using a python script in root config directory |
| [#3439](https://github.com/ISISComputingGroup/IBEX/issues/3439) | Minor | Replaced all IBEX GUI icons and icon licensing information |
| [#3586](https://github.com/ISISComputingGroup/IBEX/issues/3586) | Minor | Reflectometry server appears to start and stop, with parameters that are interesting and archived |
| [#3580](https://github.com/ISISComputingGroup/IBEX/issues/3580) | Minor | Axis record preserves units from underlying motor record  |
| [#3577](https://github.com/ISISComputingGroup/IBEX/issues/3577) | Minor | Added "in position" LEDs for each individual position on the Motion Set Points (few) OPI |
| [#2669](https://github.com/ISISComputingGroup/IBEX/issues/2669) | Major | Centralised the way data is pushed to the instrument experiment users database. |
| [#3656](https://github.com/ISISComputingGroup/IBEX/issues/3656) | Minor | Jaws motion is now more clearly highlighted on the Jaws/Jaws Manager views. |
| [#3550](https://github.com/ISISComputingGroup/IBEX/issues/3550) | Minor | MK3 Chopper OPI now provides clearer indication of local/remote modes |
| [#3641](https://github.com/ISISComputingGroup/IBEX/issues/3641) | Minor | Danfysik new Choice Button power toggle |
| [#3469](https://github.com/ISISComputingGroup/IBEX/issues/3469) | Minor | McLennan homing mode 3 changed, reapplies offset after home|
| [#3476](https://github.com/ISISComputingGroup/IBEX/issues/3476) | Minor | IRIS: Add support for the Keithley 2001 digital multimeter.|
|[#3409](https://github.com/ISISComputingGroup/IBEX/issues/3409) | Minor | Add Muon separator stability logic |
|[#3697](https://github.com/ISISComputingGroup/IBEX/issues/3697) | Patch | Fix a bug causing macros to be set incorrectly when copying synoptic components |
|[#3677](https://github.com/ISISComputingGroup/IBEX/issues/3677) | Patch | Allow scrolling of macros and PVs within IOC view for IOCs in a component when remote |

Change Types: 

* Major - Backward compatible breaking change
* Minor - Change in API/functionality
* Patch - Bug fix no change in functionality

## Changes to make on specific instruments when releasing

- Ticket 2548: Inform instrument scientists that `genie_python` has been updated. In the latest version, type checking on blocks is more strict. Specifically, floats cannot be passed to enumerated record types. If they do, they'll get an error message `Expected int, got float`

- Ticket 3077: Switch Iris sample changer configurations to use homing mode 3.

Liveview has been substantially enhanced, but now some settings are in different places and it will need to be reconfigured. It is currently only used on ZOOM and LARMOR and the following settings need applying:  
```
LARMOR

x pixels:   512
y pixels:     80
starting spectrum:   11
spec mode : event
data mode: tofsummed
rotation:     Rot270Mirror

ZOOM

x pixels:   512
y pixels:     192
starting spectrum:   9 
spec mode: event
data mode: tofsummed
rotation:     Rot180
```

### All instruments

- Ticket 1197: At next instrument scientist meeting, ask whether they'd like to migrate to the new sample stack


# Changes merged into master

### Instrument Specific Changes
Changes made for a particular instrument

| Instrument| Ticket | Type  | Change |
| --------- | ------ | ------| ------------- |
| Tosca | [#3455](https://github.com/ISISComputingGroup/IBEX/issues/3455) | Minor | Add support for Tosca sample positioner |
| Gem / Polaris | [#3296](https://github.com/ISISComputingGroup/IBEX/issues/3296) + [#3681](https://github.com/ISISComputingGroup/IBEX/issues/3681) | Minor | Added Induction furnace IOC |
| Osiris | [#3460](https://github.com/ISISComputingGroup/IBEX/issues/3460) | Minor | Added support for the OSIRIS beryllium filter |
| RIKENFE | [#3314](https://github.com/ISISComputingGroup/IBEX/issues/3314) | Minor | Update RIKENFE Power supplies to be the same as are working on the instrument |
| Osiris | [#3629](https://github.com/ISISComputingGroup/IBEX/issues/3629) | Minor | OSIRIS: Be filter motor set points and Lakeshore IOC |
|MuonFE | [#3408](https://github.com/ISISComputingGroup/IBEX/issues/3408) | Minor | Added IOC to display Status of the Separator PSU |
|INES| [#3577](https://github.com/ISISComputingGroup/IBEX/issues/3577)  | Minor | INES: Neutron Camera Positioner |
|TOSCA |[#3696](https://github.com/ISISComputingGroup/IBEX/issues/3696) | Minor | TOSCA: Add support fourth Lakeshore 218 IOC |
|LOQ |[#3479](https://github.com/ISISComputingGroup/IBEX/issues/3479) | Minor | Add support for LOQ integrating detector card to liveview |

### Features

| Ticket | Type  | Change |
| ------ | ------| ------------- |
| [#3551](https://github.com/ISISComputingGroup/IBEX/issues/3551) | Minor | Reflectometry server has different movement depending on move parameter and move beamline. |

### Devices

| Ticket | Type  | Change |
| ------ | ------| ------------- |
| [#3468](https://github.com/ISISComputingGroup/IBEX/issues/3468) | Patch | Fix mclennan slow communications |
| [#3463](https://github.com/ISISComputingGroup/IBEX/issues/3463) | Minor | Added vertical-only jaws OPI |
| [#3524](https://github.com/ISISComputingGroup/IBEX/issues/3524) | Minor | Can set instrument prefix to non-local instrument on MK3 Chopper OPI |



###  IBEX Client

| Ticket | Type  | Change |
| ------ | ----  | ------------- |
| [#3341](https://github.com/ISISComputingGroup/IBEX/issues/3341) | Patch | Log plots are now closed when switching to a different instrument. |
| [#3207](https://github.com/ISISComputingGroup/IBEX/issues/3207) | Patch | DAE synoptic icon no longer points to DAE perspective, live view synoptic icon now works |
| [#3480](https://github.com/ISISComputingGroup/IBEX/issues/3480) | Patch | Allowed access to the motor details via the galil engineering screen, regardless of manager mode |
| [#3488](https://github.com/ISISComputingGroup/IBEX/issues/3488) | Patch | Fixed bug where synoptics could not be deleted |
| [#3504](https://github.com/ISISComputingGroup/IBEX/issues/3504) | Patch |Total uAh is incorrect on run information panel |
| [#3554](https://github.com/ISISComputingGroup/IBEX/issues/3554) | Patch | Fixed bug where block window would judder if at the wrong size |
| [#3515](https://github.com/ISISComputingGroup/IBEX/issues/3515) | Patch | Added OPI duplicate key test and removed existing duplicates |
| [#3427](https://github.com/ISISComputingGroup/IBEX/issues/3427) | Minor | Add XY Profile option for Detector Live View |
| [#3369](https://github.com/ISISComputingGroup/IBEX/issues/3369) | Minor | NICOS now displays the name of the script that is currently running. |
|[#3628](https://github.com/ISISComputingGroup/IBEX/issues/3628) | Minor | Add Instrument updating dialogue box when DAE busy |
|[#3631](https://github.com/ISISComputingGroup/IBEX/issues/3631) | Minor | Add ROI and configuration/settings to liveview |
| [#3545](https://github.com/ISISComputingGroup/IBEX/issues/3545) | Minor | Add TOF v Pixel liveview |
| [#3630](https://github.com/ISISComputingGroup/IBEX/issues/3630) | Minor | Add area detector stats plugin for liveview |

### Interfaces

| Ticket | Type  | Change |
| ------ | ------| ------------- |
| [#2777](https://github.com/ISISComputingGroup/IBEX/issues/2777) | Minor | Correct Group/Block ordering on Instrument Status web frontend |


### Performance

| Ticket | Type  | Change |
| ------ | ------| ------------- |

### genie_python

| Ticket | Type  | Change |
| ------ | ------| ------------- |
| [#2658](https://github.com/ISISComputingGroup/IBEX/issues/2658) | Minor | Warning message on `g.begin()` if DAE is in simulation mode  |

### IBEX Server

| Ticket | Type  | Change |
| ------ | ------| ------------- |
| [#3342](https://github.com/ISISComputingGroup/IBEX/issues/3342) | Patch | Fix inconsistent behaviour when using PV values |
| [#3422](https://github.com/ISISComputingGroup/IBEX/issues/3422) | Minor | looking for IOCs not only in master |
| [#3419](https://github.com/ISISComputingGroup/IBEX/issues/3419) | Patch | Fixed address list to allow clients to connect through a VPN |
| [#3627](https://github.com/ISISComputingGroup/IBEX/issues/3627) | Minor | Set STATETRANS (busy) variable during wiring table changes |


### Development & Deployment process

| Ticket | Type  | Change |
| ------ | ------| ------------- |
| [#3500](https://github.com/ISISComputingGroup/IBEX/issues/3500) | Patch | Fix deployment script dividing by zero when motor resolution is not set |


### Other

| Ticket | Type  | Change |
| ------ | ------| ------------- |
| [#2448](https://github.com/ISISComputingGroup/IBEX/issues/2448) | Patch| Dataweb: Move run control PVs to block archiver |


Change Types: 

* Major - Backward compatible breaking change
* Minor - Change in API/functionality
* Patch - Bug fix no change in functionality

# Dependencies

what | version | where | last updated/checked
---- | ------- | ----- | --------------------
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

# genie_python Dependencies
what | version | last updated/checked
---- | ------- | --------------------
`unittest-xml-reporting` | 2.2 | 2018-09-24