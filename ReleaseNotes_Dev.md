
# Changes in software but still on a branch

## Changes to make on specific instruments when releasing

- Ticket 2548: Inform instrument scientists that `genie_python` has been updated. In the latest version, type checking on blocks is more strict. Specifically, floats cannot be passed to enumerated record types. If they do, they'll get an error message `Expected int, got float`

- Ticket 3077: Switch Iris sample changer configurations to use homing mode 3.

### All instruments

- Ticket 1197: At next instrument scientist meeting, ask whether they'd like to migrate to the new sample stack

## Summary of all changes

| Ticket | Type  | Change |
| ------ | ----  | ------------- |
| [#651](https://github.com/ISISComputingGroup/IBEX/issues/651) | Minor | HIFI Cryomag IOC/emulator/OPI/tests |
| [#3134](https://github.com/ISISComputingGroup/IBEX/issues/3134) | Minor | Fix potential issues possibly leading to an accidental ramp. |
| [#2994](https://github.com/ISISComputingGroup/IBEX/issues/2994) | Minor | Calculate temperature and drift values for Keithley 2700 IOC |
| [#3404](https://github.com/ISISComputingGroup/IBEX/issues/3404) | Minor| Added IOC to display Status of the Kicker PSU |
| [#3207](https://github.com/ISISComputingGroup/IBEX/issues/3207) | Patch | Fixes DAE Synoptic type/icon acting strangely |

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

- For the FINS PLC Vacuum controller, you should add a configuration file to `configuration\fins\`. The important points to change are the IP address and the `Q` macro, which is just the prefix to address the PLC by:
```
#Init and connect
finsUDPInit("PLC", "$(PLCIP=<ip-address>)", "TCP")

## Load our record instances

dbLoadRecords("${TOP}/db/zoom-vacuum.db","P=$(MYPVPREFIX),Q=VACUUM:,RECSIM=$(RECSIM=0),DISABLE=$(DISABLE=0)")
```

# Changes merged into master

### Features

| Ticket | Type  | Change |
| ------ | ------| ------------- |


### Devices

| Ticket | Type  | Change |
| ------ | ------| ------------- |


###  IBEX Client

| Ticket | Type  | Change |
| ------ | ----  | ------------- |
| [#3341](https://github.com/ISISComputingGroup/IBEX/issues/3341) | Patch | Log plots are now closed when switching to a different instrument. |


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


