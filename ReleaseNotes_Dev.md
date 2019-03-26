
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
|[#3172](https://github.com/ISISComputingGroup/IBEX/issues/3172)| Minor | Add heartbeat to remaining XYGraphs  |
|[#2788](https://github.com/ISISComputingGroup/IBEX/issues/2788)| Patch | Fixed logging IOC messages to have correct time |
|[#3960](https://github.com/ISISComputingGroup/IBEX/issues/3960)|Minor| Genie Python: CSET/CGET issue a warning if block is in alarm |
|[#3964](https://github.com/ISISComputingGroup/IBEX/issues/3964)|Minor| Eurotherm: OPI redesign to clarify ramp & temperature set-points |
|[#3783](https://github.com/ISISComputingGroup/IBEX/issues/3783)| Minor | IOC: NIMA Trough device is now available |
|[#3881](https://github.com/ISISComputingGroup/IBEX/issues/3881)| Minor | IOC: Knauer 1050 can now pump for a set time/volume or continuously |
|[#4004](https://github.com/ISISComputingGroup/IBEX/issues/4004)| Minor | IBEX GUI: Knauer 1050 updated OPI |
|[#3992](https://github.com/ISISComputingGroup/IBEX/issues/3992)| Minor | Add support for Lakeshore 340 temperature controller. |
|[#4103](https://github.com/ISISComputingGroup/IBEX/issues/4103)| Patch | Triton fridge will now automatically set closed loop to on when sending a temperature setpoint. Add ability to save which PID table to use as part of configuration. |
|[#4028](https://github.com/ISISComputingGroup/IBEX/issues/4028)| Patch | GEM/HRPD/POLARIS sample changer: Add code to recover from dropped sample and sample changer power-cycle. |
|[#4135](https://github.com/ISISComputingGroup/IBEX/issues/4135)| Minor | Implement upgrade script to automatically upgrade instruments to MySQL 8 - see [update dependencies ticket](https://github.com/ISISComputingGroup/IBEX/issues/3506). |
|[#4124](https://github.com/ISISComputingGroup/IBEX/issues/4124)| Patch | Spin flipper: limit amplitude to 3A, and delta T to less than zero. |
|[#4152](https://github.com/ISISComputingGroup/IBEX/issues/4152)| Patch | Fix exception when using `g.cset` with keyword arguments. |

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
| MUONFE | [#3975](https://github.com/ISISComputingGroup/IBEX/issues/3975) | Patch | Add aliases to the Muon front end separator and NGPS iocs for compatibility with the labview wrapper (note: this was patched on MUONFE Feb 2019) |
| LET | [#3738](https://github.com/ISISComputingGroup/IBEX/issues/3738)| Minor | Add support for Mezei spin flipper (note: this was patched on LET Mar 2019). |
| LET | [#3995](https://github.com/ISISComputingGroup/IBEX/issues/3995)| Minor | IPS driver will now report either the persistent or supplied field automatically depending on it's mode (note: this was patched on LET Mar 2019). |
| POLARIS | [#4042](https://github.com/ISISComputingGroup/IBEX/issues/4042)| Minor | Induction furnace: add options to select sample holder and read thermocouple faults (note: this was patched on POLARIS Mar 2019) |

### Devices

| Ticket | Type | Device | Change |
| ------ | --- |------| ------------- |
|[#3969](https://github.com/ISISComputingGroup/IBEX/issues/3969)|Minor| Moxa ioLogik 12XX | Scaling factor for units is available |
|[#4034](https://github.com/ISISComputingGroup/IBEX/issues/4034)| Minor | Galil motors | Added a De-Energise switch to Motor Details page |
|[#3923](https://github.com/ISISComputingGroup/IBEX/issues/3923)| Minor | JASCO PU-4180 | Added support for JASCO PU-4180 HPLC Pump |
|[#3971](https://github.com/ISISComputingGroup/IBEX/issues/3971)| Patch | Julabo water baths | Add options for hardware & software flow control to be enabled (default is off) |
|[#3781](https://github.com/ISISComputingGroup/IBEX/issues/3781)| Minor | Knauer K-6 | Added support for Knauer Electric Valve Drive K-6 |
|[#4063](https://github.com/ISISComputingGroup/IBEX/issues/4063)| Patch | Keithley 2400 | Minor improvements to user interface. |

###  IBEX Client

| Ticket | Type  | Change |
| ------ | ----  | ------------- |
|[#3986](https://github.com/ISISComputingGroup/IBEX/issues/3986)| Patch | Add beam energy, bunch length and extract delay parameters to beam status view. |
|[#2281](https://github.com/ISISComputingGroup/IBEX/issues/2281)| Minor | Add ability to zoom and set custom scales on detector spectra plots |
|[#3605](https://github.com/ISISComputingGroup/IBEX/issues/3605)| Minor | IOC's auto-start/restart by default when added to a configuration. |
|[#4059](https://github.com/ISISComputingGroup/IBEX/issues/4059)| Minor | Added duplicate PV Values button. |

### Performance

| Ticket | Type  | Change |
| ------ | ------| ------------- |
|[#3859](https://github.com/ISISComputingGroup/IBEX/issues/3859)| Patch | Adds appropriate memory usage limits to Java processes |
|[#3764](https://github.com/ISISComputingGroup/IBEX/issues/3764)| Minor | IBEX GUI: Fixed bug that resulted slowdown of jaws OPI |
|[#3606](https://github.com/ISISComputingGroup/IBEX/issues/3606)| Minor | Can now view CPU and memory usage of the GUI remotely for debugging purposes |

### genie_python

| Ticket | Type  | Change |
| ------ | ------| ------------- |
|[#3974](https://github.com/ISISComputingGroup/IBEX/issues/3974)| Patch | Fixed bug where scripts directory was not getting appended to load_script |
|[#3998](https://github.com/ISISComputingGroup/IBEX/issues/3998)| Minor | Send TCPIP command added to genie python |
|[#3953](https://github.com/ISISComputingGroup/IBEX/issues/3953)|Minor| IBEX GUI: During Python console start-up the location of instrument scripts is displayed |
|[#4070](https://github.com/ISISComputingGroup/IBEX/issues/4070)| Patch | Fix issue with keyboard interrupts in python console. |


### Development & Deployment process

| Ticket | Type  | Change |
| ------ | ------| ------------- |
|[#3862](https://github.com/ISISComputingGroup/IBEX/issues/3862)| Minor | System Tests: New tests to determine if memory limits reached for large configuration |
|[#4201](https://github.com/ISISComputingGroup/IBEX/issues/4201)| Patch | Fix build failure when `sh.exe` is on the system path |


### Other

| Ticket | Type  | Change |
| ------ | ------| ------------- |
|[#3506](https://github.com/ISISComputingGroup/IBEX/issues/3506)| Minor | Update dependencies (`MySQL 8`, `Eclipse 4.8`, `ActiveMQ 5.15.7`, `Tycho 1.2`, `Jacoco 0.8.2`, `JeroMQ 0.5.0`, `PyDev 6.5.0`, `Py4j 0.10.8`, `CS-Studio 4.6`)  |
|[#4070](https://github.com/ISISComputingGroup/IBEX/issues/4070)| Patch | Update various python dependencies: `numpy 1.13.3 -> 1.16.2`, `scipy 0.19.1 -> 1.2.1`, `pcaspy 0.6.5 -> 0.7.1`, `cachannel 3.0.2 -> 3.0.4`, `ipython 4.2 -> 5.8`, `watchdog 0.8.3 -> 0.9.0`, `gitpython 2.1.8 -> 2.1.11`, `requests 2.18.4 -> 2.20.1`, `stomp.py 4.1.18 -> 4.1.21` |

Change Types: 

* Major - Backward compatible breaking change
* Minor - Change in API/functionality
* Patch - Bug fix no change in functionality

# Dependencies

### Server dependencies

what | version | where | last updated/checked
---- | ------- | ----- | --------------------
| `EPICS` | 3.15.5 | server | 2018-06-01 (latest stable)
| `git` | 2.19.1-64 | system | -
| `MySQL` | 8.0.15.0 | system | 2019-03-18
| `MySQL connector/j` | 5.1.46 | EPICS\ISIS\IocLogServer | 2018-06-01
| `Java JRE` | 1.8.0 update 171 | system | 2018-06-01
| `ActiveMQ` | 5.15.7 | server | 2019-03-18
| `joda-time` | 2.10 | server | 2018-06-01
| `commons-codec`  | 1.11  | server | 2018-06-01
| `seq` epics support module | 2.1.21 | EPICS | out of date there is at least 2.2.5 | - 
| `csm` epics support module | 4-3 | EPICS | out of date there is at least 4-4 | - 

### GUI Dependencies

Dependency | Version | last updated/checked
---- | ------- | --------------------
| `Java` | OpenJDK version 1.8.0_202 | March 2019 |
| `Eclipse RCP` | 4.8 | March 2019 |
| `CS-Studio` | 4.6 | March 2019 |
| `MySQL connector/j` | 5.1.46 | March 2019 |
| `py4j` | 0.10.8 | March 2019 |
| `tycho` | 1.2 | March 2019 |
| `jeroMQ` | 0.5.0 | March 2019 |
| `jacoco` | 0.8.2 | March 2019 |
| `pydev` | 6.5.0 | March 2019 |
| `opal` | 1.0.0 | see ticket  #3270 |
| `log4j` | 2.3 | 2018-06-01 |
| `ActiveMQ` | 5.15.7 | March 2019 |
| `joda-time` | 2.10 | server | 2018-06-01 |
| `commons-codec` | 1.11 | 2018-06-01 |

### genie_python Dependencies

what | version | last updated/checked
---- | ------- | --------------------
| `unittest-xml-reporting` | 2.2 | 2018-09-24 |
| `numpy` | 1.16.2 | March 2019 |
| `scipy` | 1.2.1 | March 2019 |
| `pcaspy` | 0.7.1 | March 2019 |
| `CaChannel` | 3.0.4 | March 2019 |
| `iPython` | 5.8 | March 2019 |
| `watchdog` | 0.9.0 | March 2019 |
| `gitpython` | 2.1.11 | March 2019 |
| `requests` | 2.20.1 | March 2019 |
| `stomp.py` | 4.1.21 | March 2019 | 