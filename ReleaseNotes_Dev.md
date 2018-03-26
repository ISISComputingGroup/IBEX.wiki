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

# Changes in software but still on a branch

## Changes to make on specific instruments when releasing

- Ticket 2548: Inform instrument scientists that `genie_python` has been updated. In the latest version, type checking on blocks is more strict. Specifically, floats cannot be passed to enumerated record types. If they do, they'll get an error message `Expected int, got float`

### All instruments

- Ticket 1197: At next instrument scientist meeting, ask whether they'd like to migrate to the new sample stack

## Summary of all changes

| Ticket | Type  | Change |
| ------ | ----  | ------------- |
| [#651](https://github.com/ISISComputingGroup/IBEX/issues/651) | Minor | HIFI Cryomag IOC/emulator/OPI/tests |
| [#2887](https://github.com/ISISComputingGroup/IBEX/issues/2887) | Minor | Display raw readback values in Lakeshore460 |
| [#3020](https://github.com/ISISComputingGroup/IBEX/issues/3020) | Patch | Allow float values in waitfor_time() |
| [#2873](https://github.com/ISISComputingGroup/IBEX/issues/2873) | Minor | E4 - show current config |
| [#2716](https://github.com/ISISComputingGroup/IBEX/issues/2716) | Minor | Ideas for sharing code between instrument scientists |
| [#2916](https://github.com/ISISComputingGroup/IBEX/issues/2916) | Minor | Reduce logging when disconnected |
| [#2927](https://github.com/ISISComputingGroup/IBEX/issues/2927) | Minor | Genie_python command to set DAE simulation mode |
| [#2730](https://github.com/ISISComputingGroup/IBEX/issues/2730) | Minor | Allow plotting multiple PVs |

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
| [#2904](https://github.com/ISISComputingGroup/IBEX/issues/2904) | Minor | Journal viewer: pagination |
| [#2905](https://github.com/ISISComputingGroup/IBEX/issues/2905) | Minor | Put journal viewer data into tabular form |
| [#2541](https://github.com/ISISComputingGroup/IBEX/issues/2541) | Minor | Show the NICOS output in the IBEX GUI |
| [#2869](https://github.com/ISISComputingGroup/IBEX/issues/2542) | Minor | Can send pause/resume/stop commands to NICOS from GUI |

### Devices

| Ticket | Type  | Change |
| ------ | ------| ------------- |
| [#2992](https://github.com/ISISComputingGroup/IBEX/issues/2992) | Minor | Fix SANDALS SM300 (no flow control). |
| [#2914](https://github.com/ISISComputingGroup/IBEX/issues/2914) | Minor | Add PID table to triton |
| [#3005](https://github.com/ISISComputingGroup/IBEX/issues/3005) | Minor | Add third KEPCO IOC |
| [#2961](https://github.com/ISISComputingGroup/IBEX/issues/2961) | Minor | Galil homing routines now use the same acceleration as normal moves |
| [#2838](https://github.com/ISISComputingGroup/IBEX/issues/2838) | Minor | Individual interlocks for danfysik 8000 |
| [#3003](https://github.com/ISISComputingGroup/IBEX/issues/3003) | Patch | Add IP macro to HVCAEN |


### UI

| Ticket | Type  | Change |
| ------ | ------| ------------- |
| [#2222](https://github.com/ISISComputingGroup/IBEX/issues/2222) | Minor | Fix issue where IOC macro values were appearing in the GUI when they shouldn't. |
| [#2889](https://github.com/ISISComputingGroup/IBEX/issues/2889) | Patch | Display units in log plotter perspective. |
| [#2869](https://github.com/ISISComputingGroup/IBEX/issues/2869) | Patch | Make DAE simulation mode even more obvious |
| [#2646](https://github.com/ISISComputingGroup/IBEX/issues/2646) | Minor | Eurotherm OPI: Prevent autofocus on toggle ramp button |

### Interfaces

| Ticket | Type  | Change |
| ------ | ------| ------------- |

### Performance

| Ticket | Type  | Change |
| ------ | ------| ------------- |

### Back end

| Ticket | Type  | Change |
| ------ | ------| ------------- |
| [#2971](https://github.com/ISISComputingGroup/IBEX/issues/2971) | Patch | Fix disconnected monitor blocks |
| [#2916](https://github.com/ISISComputingGroup/IBEX/issues/2916) | Patch | Reduced logging for repeated messages on stream devices |

### Development process

| Ticket | Type  | Change |
| ------ | ------| ------------- |
| [#2939](https://github.com/ISISComputingGroup/IBEX/issues/2939) | Minor | Add a script for installing a release on a new instrument |
| [#2870](https://github.com/ISISComputingGroup/IBEX/issues/2870) | Minor | Add tests for motion set points |
| [#2959](https://github.com/ISISComputingGroup/IBEX/issues/2959) | Minor | Add checking & warning for simulation mode in config and globals |
| [#2942](https://github.com/ISISComputingGroup/IBEX/issues/2942) | Minor | Add a script which detects changes to DB files. |

### Other

| Ticket | Type  | Change |
| ------ | ------| ------------- |
| [#2990](https://github.com/ISISComputingGroup/IBEX/issues/2990) | Minor | Windows control characters in `genie_python` paths no longer prevent DAE tables from loading |
| [#3029](https://github.com/ISISComputingGroup/IBEX/issues/3029) | Minor | Add script for monitoring EPICS archive rates |


Change Types: 

* Major - Backward compatible breaking change
* Minor - Change in API/functionality
* Patch - Bug fix no change in functionality
