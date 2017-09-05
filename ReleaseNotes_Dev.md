# Dependencies

- MySQL 5.6.34
- JRE 1.8.0 update 121

# Changes in software but still on a branch

## Changes to make on specific instruments when releasing

### All instruments

### MUONFE

- [Ticket 2334](https://github.com/ISISComputingGroup/IBEX/issues/2334): The muon_front_end OPI has been removed in favour of a single slit set OPI.
  * Remove the synoptic called "slits"
  * In the MuonFE synoptic, change the "momentum slits" item to refer to the new OPI

## Summary of all changes

| Ticket | Type  | Change |
| ------ | ----  | ------------- |
|  [#1672](https://github.com/ISISComputingGroup/IBEX/issues/1672) | Patch | Hide groups containing only hidden blocks |
| [#2437](https://github.com/ISISComputingGroup/IBEX/issues/2437)  | Minor | Add IOC for X-Y Beamstop |
| [#2521](https://github.com/ISISComputingGroup/IBEX/issues/2521)  | Minor | Added engin-x collimator step scan script |
| [#2522](https://github.com/ISISComputingGroup/IBEX/issues/2522)  | Minor | Added engin-x collimator continuous scan script |
| [#2508](https://github.com/ISISComputingGroup/IBEX/issues/2508)  | Patch | Set PVs by string in Genie Python  |
| [#2520](https://github.com/ISISComputingGroup/IBEX/issues/2520)  | Minor | Add LvDCOM IOC for engin-x collimators |
| [#2334](https://github.com/ISISComputingGroup/IBEX/issues/2334)  | Minor | Add OPI for slit set with a single degree of freedom |
| [#2531](https://github.com/ISISComputingGroup/IBEX/issues/2531)  | Patch | Fix modbus excessive logging on disconnect (for SKF choppers) |
| [#651](https://github.com/ISISComputingGroup/IBEX/issues/651) | Minor | HIFI Cryomag IOC/emulator/OPI/tests |


Change Types: 

* Major - Backward compatible breaking change
* Minor - Change in API/functionality
* Patch - Bug fix no change in functionality

# Changes in software for Zoom Commissioning

## Changes to make on specific instruments when releasing

### All instruments

### POLARIS

- [Ticket 2314](https://github.com/ISISComputingGroup/IBEX/issues/2314): The PV names on the rotating sample changer have been updated. 
  * In Polaris' configurations, replace the block which points at `ROTSC_01:MOVE_TO_POSN` to point at `ROTSC_01:POSN:SP`

### HRPD

- [Ticket 2314](https://github.com/ISISComputingGroup/IBEX/issues/2314): The PV names on the rotating sample changer have been updated. 
  * In HRPD's configurations, look for any block which points at `ROTSC_01:MOVE_TO_POSN` and change it to point at `ROTSC_01:POSN:SP`
  * In HRPD's configurations, look for any block which points at `ROTSC_01:MOVE_TO_POSN:NO_LOWER` and change it to point at `ROTSC_01:POSN:NO_LOWER:SP`

### ALF

- [Ticket 2288](https://github.com/ISISComputingGroup/IBEX/issues/2288): One of Alf's goniometer axes has been renamed from THETA to RROT. 
  * In the following file: `\\NDXALF\c$\Instrument\Settings\config\NDXALF\configurations\galil\axes.cmd`, edit line 2 to contain `AXIS=RROT` instead of `AXIS=THETA`
  * In the "Jaws and Goniometer" component, change the block that points at "THETA" to point at "RROT"

#### Ticket 2990
The McLennan macro `MODE` has been replaced with `CMOD`, which is less generic. Make sure that any McLennans have their macros migrated. This is especially relevant for **IRIS** and **VESUVIO**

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

## Summary of all changes

| Ticket | Type  | Change |
| ------ | ------| ------------- |

Change Types: 

* Major - Backward compatible breaking change
* Minor - Change in API/functionality
* Patch - Bug fix no change in functionality
