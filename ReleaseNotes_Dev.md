
# Changes in software but still on a branch

## Changes to make on specific instruments when releasing

- Ticket 2548: Inform instrument scientists that `genie_python` has been updated. In the latest version, type checking on blocks is more strict. Specifically, floats cannot be passed to enumerated record types. If they do, they'll get an error message `Expected int, got float`

- Ticket 3077: Switch Iris sample changer configurations to use homing mode 3.

### All instruments

- Ticket 1197: At next instrument scientist meeting, ask whether they'd like to migrate to the new sample stack

### LARMOR

(3010) In `configurations/banner.xml`, add a local PV called "Bump strip" pointing at `MOT:BUMP_STOP`. Check this appears in the spangle banner.

### ZOOM

(3010) Copy the files from `motorextensions\master\settings\zoom_bump_strip` into `configurations\galil`

(3010) In `configurations/banner.xml`, add a local PV called "Bump strips" pointing at `MOT:BUMPSTRIP:ANY`. Check this appears in the spangle banner.

## Summary of all changes

| Ticket | Type  | Change |
| ------ | ----  | ------------- |
| [#651](https://github.com/ISISComputingGroup/IBEX/issues/651) | Minor | HIFI Cryomag IOC/emulator/OPI/tests |
| [#3020](https://github.com/ISISComputingGroup/IBEX/issues/3020) | Patch | Allow float values in waitfor_time() |
| [#2873](https://github.com/ISISComputingGroup/IBEX/issues/2873) | Minor | E4 - show current config |
| [#2988](https://github.com/ISISComputingGroup/IBEX/issues/2988) | Patch | Changes to protect against 600Hz issue in MERLIN chopper driver |
| [#2069](https://github.com/ISISComputingGroup/IBEX/issues/2069) | Patch | Format values the same way on the web dashboard as the GUI. |
| [#3134](https://github.com/ISISComputingGroup/IBEX/issues/3134) | Minor | Fix potential issues possibly leading to an accidental ramp. |
| [#3089](https://github.com/ISISComputingGroup/IBEX/issues/3089) | Minor | On config change, only restart IOCs that need it |
| [#3010](https://github.com/ISISComputingGroup/IBEX/issues/3010) | Minor | Make spangle banner configurable and add bump strip statuses for zoom |
| [#2994](https://github.com/ISISComputingGroup/IBEX/issues/2994) | Minor | Calculate temperature and drift values for Keithley 2700 IOC |
| [#3004](https://github.com/ISISComputingGroup/IBEX/issues/3004) | Minor | HV Caen status set to on/ramping up/down is now a macro. |
| [#2872](https://github.com/ISISComputingGroup/IBEX/issues/2872) | Minor | In the E4 prototype, parts can no longer be minimised/maximised and the instrument status and blocks parts can no longer be closed. |
| [#3137](https://github.com/ISISComputingGroup/IBEX/issues/3137) | Minor | ArchiveEngine now uses archive rate rather than normal monitor rate. |
| [#2593](https://github.com/ISISComputingGroup/IBEX/issues/2593) | Minor | Add Oxford Instruments ITC IOC. |
| [#2593](https://github.com/ISISComputingGroup/IBEX/issues/2593) | Minor | Add Oxford Instruments IPS IOC. |

Change Types: 

* Major - Backward compatible breaking change
* Minor - Change in API/functionality
* Patch - Bug fix no change in functionality

# Changes in software for Zoom Commissioning



### ZOOM COMMISSIONING (Do not transfer until ZOOM commissioning)
- Set up the `axes.cmd` file to point the sample changer at the correct PVs. An example is:
```
$(IFDMC01) dbLoadRecords("$(AXIS)/db/axis.db","P=$(MYPVPREFIX)MOT:,AXIS=STACK:X,mAXIS=MTR0101")
$(IFDMC01) dbLoadRecords("$(AXIS)/db/axis.db","P=$(MYPVPREFIX)MOT:,AXIS=STACK:Y,mAXIS=MTR0102")
$(IFDMC01) dbLoadRecords("$(AXIS)/db/axis.db","P=$(MYPVPREFIX)MOT:,AXIS=STACK:ZHI,mAXIS=MTR0103")
$(IFDMC01) dbLoadRecords("$(AXIS)/db/axis.db","P=$(MYPVPREFIX)MOT:,AXIS=STACK:THETA,mAXIS=MTR0104")
$(IFDMC01) dbLoadRecords("$(AXIS)/db/axis.db","P=$(MYPVPREFIX)MOT:,AXIS=STACK:PSI,mAXIS=MTR0105")
$(IFDMC01) dbLoadRecords("$(AXIS)/db/axis.db","P=$(MYPVPREFIX)MOT:,AXIS=STACK:CHI,mAXIS=MTR0106")
$(IFDMC01) dbLoadRecords("$(AXIS)/db/axis.db","P=$(MYPVPREFIX)MOT:,AXIS=STACK:ZLO,mAXIS=MTR0107")
$(IFDMC02) dbLoadRecords("$(AXIS)/db/axis.db","P=$(MYPVPREFIX)MOT:,AXIS=STACK:XRAIL,mAXIS=MTR0201")
$(IFDMC02) dbLoadRecords("$(AXIS)/db/axis.db","P=$(MYPVPREFIX)MOT:,AXIS=STACK:YRAIL,mAXIS=MTR0202")
```
This will point the first 7 PVs (JJ X-Ray movements) at galil controller 1 and the last 2 (rail movement) at galil controller 2.

- When commissioning Julabo the read termination character may need to be set to be `\n` not `\r\n`.

- For the FINS PLC Vacuum controller you should add a configuration file to `configuration\fins\`. The important points to change are the IP address and the `Q` macro, which is just the prefix to address the PLC by:
```
#Init and connect
finsUDPInit("PLC", "$(PLCIP=<ip-address>)", "TCP")

## Load our record instances

dbLoadRecords("${TOP}/db/zoom-vacuum.db","P=$(MYPVPREFIX),Q=VACUUM:,RECSIM=$(RECSIM=0),DISABLE=$(DISABLE=0)")
```

# Changes merged into master

## Changes to make on specific instruments when releasing

## All instruments

## IBEX changes

### Features

| Ticket | Type  | Change |
| ------ | ------| ------------- |

### Devices

| Ticket | Type  | Change |
| ------ | ------| ------------- |
| [#3191](https://github.com/ISISComputingGroup/IBEX/issues/3191) | Minor | Beckhoff now autosaves parameters. |

### UI

| Ticket | Type  | Change |
| ------ | ------| ------------- |

### Interfaces

| Ticket | Type  | Change |
| ------ | ------| ------------- |

### Performance

| Ticket | Type  | Change |
| ------ | ------| ------------- |

### genie_python

| Ticket | Type  | Change |
| ------ | ------| ------------- |

### IBEX Server

| Ticket | Type  | Change |
| ------ | ------| ------------- |

### Development process

| Ticket | Type  | Change |
| ------ | ------| ------------- |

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
MySQL | 5.7.21 | system | 	24-01-2018
Java JRE | 1.8.0 update 161 | system | 	24-01-2018
ActiveMQ | 5.10.0 | EPICS\ISIS\ActiveMQ | out of date
EPICS | 3.15.5 | EPICS\base | ?
genie_python packages | various | genie_python\package_builder\build_python.bat | 9/2017
genie_python_3 packages | various | genie_python\package_builder\build_python_3.bat and requirements.txt | 9/2017
pydev | ? (6.3.1 for E4) | GUI as target | out of date (7/3/2014 for e4)
pydev in E4 | 6.3.1 | GUI as target | 7/3/2014
