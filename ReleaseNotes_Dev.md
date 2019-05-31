
# Changes in software but still on a branch

## Summary of all changes

| Ticket | Type  | Change |
| ------ | ----  | ------------- |
| [#3890](https://github.com/ISISComputingGroup/IBEX/issues/3890) | Minor | Disable mode added to unlink components |
| [#3889](https://github.com/ISISComputingGroup/IBEX/issues/3889) | Minor | Place components in and out of the beam in the reflectometry server |
| [#3243](https://github.com/ISISComputingGroup/IBEX/issues/3243) | Minor | Web Dashboard: flag an error if instrument time and webserver time are different |
| [#651](https://github.com/ISISComputingGroup/IBEX/issues/651) | Minor | HIFI Cryomag IOC/emulator/OPI/tests |
| [#3134](https://github.com/ISISComputingGroup/IBEX/issues/3134) | Minor | Fix potential issues possibly leading to an accidental ramp. |
| [#3404](https://github.com/ISISComputingGroup/IBEX/issues/3404) | Minor | Added IOC to display Status of the Kicker PSU |
| [#3533](https://github.com/ISISComputingGroup/IBEX/issues/3533) | Minor | Add reflectometry server to IBEX |
| [#3466](https://github.com/ISISComputingGroup/IBEX/issues/3466) | Major | Reflectometry beamline now configures using a python script in root config directory |
| [#3586](https://github.com/ISISComputingGroup/IBEX/issues/3586) | Minor | Reflectometry server appears to start and stop, with parameters that are interesting and archived |
| [#2669](https://github.com/ISISComputingGroup/IBEX/issues/2669) | Major | Centralised the way data is pushed to the instrument experiment users database. |
|[#3172](https://github.com/ISISComputingGroup/IBEX/issues/3172)| Minor | Add heartbeat to remaining XYGraphs  |
|[#2788](https://github.com/ISISComputingGroup/IBEX/issues/2788)| Patch | Fixed logging IOC messages to have correct time |
|[#3960](https://github.com/ISISComputingGroup/IBEX/issues/3960)|Minor| Genie Python: CSET/CGET issue a warning if block is in alarm |
|[#3964](https://github.com/ISISComputingGroup/IBEX/issues/3964)|Minor| Eurotherm: OPI redesign to clarify ramp & temperature set-points |
|[#3881](https://github.com/ISISComputingGroup/IBEX/issues/3881)| Minor | IOC: Knauer 1050 can now pump for a set time/volume or continuously |
|[#4004](https://github.com/ISISComputingGroup/IBEX/issues/4004)| Minor | IBEX GUI: Knauer 1050 updated OPI |
|[#4160](https://github.com/ISISComputingGroup/IBEX/issues/4160)| Patch | Muon Separator: Prevent stability always reading 5s |
|[#3688](https://github.com/ISISComputingGroup/IBEX/issues/3688)| Minor | Genie Python: change_tables now confirms files exist and have all written correctly, new get_<file_type>_table methods for detector/spectra/wiring |
|[#4333](https://github.com/ISISComputingGroup/IBEX/issues/4333)| Minor | IBEX GUI: MUONFE updated overview OPI |
|[#4347](https://github.com/ISISComputingGroup/IBEX/issues/4347)| Patch | Only forward data to kafka on real instruments |
|[#4029](https://github.com/ISISComputingGroup/IBEX/issues/4029)| Minor | JASCO: explicitly specify calculation method for pump duration/volume in timed mode |


Change Types: 

* Major - Backward compatible breaking change
* Minor - Change in API/functionality
* Patch - Bug fix no change in functionality

# Changes merged into master

### Instrument Specific Changes
Changes made for a particular instrument

| Instrument| Ticket | Type  | Change |
| --------- | ------ | ------| ------------- |

### Devices

| Ticket | Type | Device | Change |
| ------ | --- |------| ------------- |
|[#3484](https://github.com/ISISComputingGroup/IBEX/issues/3484)| Minor | TPG36X | Added support. |
|[#3720](https://github.com/ISISComputingGroup/IBEX/issues/3720)| Minor | Danfysik model 8500 | Added support. |
|[#4355](https://github.com/ISISComputingGroup/IBEX/issues/4355)| Minor | Danfysik  | Various small bug fixes for calibrated Danfysiks |
|[#3542](https://github.com/ISISComputingGroup/IBEX/issues/3542)| Minor | Reflectometry: initialise parameter setpoints on IOC startup |


###  IBEX Client

| Ticket | Type  | Change |
| ------ | ----  | ------------- |
|[#3751](https://github.com/ISISComputingGroup/IBEX/issues/3751)| Minor | IBEX GUI: Emma Fermi Chopper Lift OPI, chopper movement disabled when levitation complete. |

### Performance

| Ticket | Type  | Change |
| ------ | ------| ------------- |

### genie_python

| Ticket | Type  | Change |
| ------ | ------| ------------- |
|[#3895](https://github.com/ISISComputingGroup/IBEX/issues/3895)| Minor | Added `waitfor_pv` command in genie_python.advanced module |

### Development & Deployment process

| Ticket | Type  | Change |
| ------ | ------| ------------- |

### Other

| Ticket | Type  | Change |
| ------ | ------| ------------- |
|[#4116](https://github.com/ISISComputingGroup/IBEX/issues/4116)| Patch | Asking an IOC to stop twice now actually stops it rather than restart |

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
| `joda-time` | 2.10 | 2018-06-01 |
| `commons-codec` | 1.11 | 2018-06-01 |

### genie_python Dependencies

This list can be generated by running `python -m pip freeze`.

```
argh==0.26.2
backports-abc==0.5
backports.functools-lru-cache==1.5
backports.shutil-get-terminal-size==1.0.0
CaChannel==3.0.4
certifi==2019.3.9
chardet==3.0.4
colorama==0.4.1
contextlib2==0.5.5
coverage==4.5.3
cycler==0.10.0
decorator==4.4.0
docopt==0.6.2
docutils==0.14
enum34==1.1.6
funcsigs==1.0.2
futures==3.2.0
gitdb2==2.0.5
GitPython==2.1.11
h5py==2.9.0
idna==2.7
ipython==5.8.0
ipython-genutils==0.2.0
Jinja2==2.10.1
json-rpc==1.12.1
kafka==1.3.5
kiwisolver==1.1.0
ldap3==2.6
lewis==1.2.0
lxml==4.3.3
MarkupSafe==1.1.1
matplotlib==2.2.3
mock==3.0.5
mysql-connector==2.2.9
mysql-connector-python==8.0.16
nicos-pyctl==1.0
numpy==1.16.2
ode==0.15.2
parameterized==0.6.1
pathlib2==2.3.3
pathtools==0.1.2
pcaspy==0.7.1
pdfrw==0.4
pickleshare==0.7.5
Pillow==6.0.0
ply==3.11
prompt-toolkit==1.0.16
protobuf==3.7.1
psutil==5.6.2
py4j==0.10.8.1
pyasn1==0.4.5
pyepics==3.3.3
pyfits==3.5
pygame==1.9.6
Pygments==2.4.0
PyHamcrest==1.9.0
PyOpenGL==3.1.0
pyparsing==2.4.0
PyQt4==4.11.4
pyreadline==2.1
pyserial==3.4
python-dateutil==2.8.0
python-redmine==2.2.1
pytz==2019.1
pywin32==218
PyYAML==5.1
pyzmq==18.0.1
reportlab==3.5.21
requests==2.20.1
rsa==4.0
rst2pdf==0.94
scandir==1.10.0
scanf==1.5.2
scipy==1.2.1
semantic-version==2.6.0
simplegeneric==0.8.1
singledispatch==3.4.0.3
six==1.12.0
smartypants==2.0.1
smmap2==2.0.5
stomp.py==4.1.21
tornado==5.1.1
traitlets==4.3.2
Unidecode==1.0.23
unittest-xml-reporting==2.5.1
urllib3==1.24.3
watchdog==0.9.0
wcwidth==0.1.7
win-unicode-console==0.5
```