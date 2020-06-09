Changes merged into master but not in an official release yet.

# Highlights and Breaking Changes

| Ticket | Type | Description |
| ------ | ---- | ----------- |
| [#5401](https://github.com/ISISComputingGroup/IBEX/issues/5401) | Enhancement | genie_python now has a shortcut to block names `b.<blockname>`. This can be used wherever you would have used the name of a block. It will also autocomplete in the scripting window. |
| [#4936](https://github.com/ISISComputingGroup/IBEX/issues/4936) | Enhancement| Alarm status of blocks is now put into the Nexus file and can be filtered by Mantid|
| [#5262](https://github.com/ISISComputingGroup/IBEX/issues/5262) | Breaking Change | A new import mechanism in inst. We no longer try to do the equivalent of `import * from *` because this has caused issued with more complicated script. Instead function need to be imported manually. This means that if you want a new function to be in inst you need to update __inst__. Some instruments now only have a single inst.py file instead of a module. See [here](https://github.com/ISISComputingGroup/ibex_user_manual/wiki/Python-3#changes-with-instrument-scripts-due-to-python-3) for further details. |
| [#5451](https://github.com/ISISComputingGroup/IBEX/issues/5451) | Breaking Change | Remove the dummy argument from `g.load_script`. This will cause an error message if an old GUI runs with a new `genie_python`. It will break any user scripts where you have called `load_script` with more than one argument in a positional way. e.g. `g.load_script("my_script.py", None, False, True)` will be broken. `g.load_script("my_script.py")` and `g.load_script("my_script.py", check_script=False, warnings_as_error=True)` will both be fine.
| [#5457](https://github.com/ISISComputingGroup/IBEX/issues/5457) | Breaking Change | Remove some little used functions from genie_python: `set_title`, `set_script_dir`, `set_number_soft_periods`, `set_sample_par`, `set_beamline_par`, `set_period` removed in favour of `change_title`, `change_script_dir`, `change_number_soft_periods`, `change_sample_par`, `change_beamline_par`, `change_period` respectively. Removed `check_lowlimit_against_highlimit`, `get_absolute_path`, `is_absolute` and `get_instrument_py_name`. `get_instrument` and `set_messages_verbosity` moved into `g.adv.`. `send_tcpip` has been moved into the shared InstrumentScripts repository.

# Instrument Specific Changes

| Instrument| Ticket | Type  | Change |
| --------- | ------ | ------| ------------- |
| EMU | [#5222](https://github.com/ISISComputingGroup/IBEX/issues/5222) | Minor | Refactor script generator definitions |
| EMU | [#5133](https://github.com/ISISComputingGroup/IBEX/issues/5133) | Minor | Add booster heater scripts |
| SANS2D | [#4555](https://github.com/ISISComputingGroup/IBEX/issues/4555) | Minor | Added support for SANS2D FINS vacuum PLC |
# Devices

### Newly supported devices

| Ticket | Device |
| ------ | ------|
| [#5103](https://github.com/ISISComputingGroup/IBEX/issues/5103) | Lakeshore 372 |
| [#4918](https://github.com/ISISComputingGroup/IBEX/issues/4918) | LSI correlator IOC|
| [#5378](https://github.com/ISISComputingGroup/IBEX/issues/5378) | CRISP Flipper |

### Modified devices

| Ticket | Type | Device | Change |
| ------ | --- |------| ------------- |
| [#4831](https://github.com/ISISComputingGroup/IBEX/issues/4831) | Minor | SMS series PSU | Added startup checks to Cryogenic ltd. SMS series cryomagnet PSU IOC. |
| [#5057](https://github.com/ISISComputingGroup/IBEX/issues/5057) | Minor | SMS series PSU | Added a simple queued state machine to IOC for SMS series PSU |
| [#4871](https://github.com/ISISComputingGroup/IBEX/issues/4871) | Minor | Mezei Flipper | Modify MEZFLIPR ioc to talk to new-style software (for LET) |
| [#4488](https://github.com/ISISComputingGroup/IBEX/issues/4488) | Minor | Attocube ANC350 | Removed unused IOC for Attocube ANC350 |
| [#5190](https://github.com/ISISComputingGroup/IBEX/issues/5190) | Minor | Zero Field Controller | Change STABILITY PV to AT_SETPOINT and modified logic to give N/A when in manual mode
| [#4925](https://github.com/ISISComputingGroup/IBEX/issues/4925) | Minor | SM300 | Add missing return and param update in driver, minor improvements |
| [#5266](https://github.com/ISISComputingGroup/IBEX/issues/5266) | Minor | DaqMX (NI DAQ) |  Automatically reconnects the DAQmx if there is a transient communications fault. |
| [#5382](https://github.com/ISISComputingGroup/IBEX/issues/5382) | Minor | Keithley 2700 | Fix device stop processing after 1 day |
| [#4287](https://github.com/ISISComputingGroup/IBEX/issues/4287) | Minor | Rotating Sample Changer | Added error checking and recovery on rotating sample changer |
| [#5332](https://github.com/ISISComputingGroup/IBEX/issues/5332) | Minor | FINS PLC | Added ability to specify PLC node |
| [#4999](https://github.com/ISISComputingGroup/IBEX/issues/4999) | Minor | LSI Correlator | Added ability to save to vendor format. |
| [#5412](https://github.com/ISISComputingGroup/IBEX/issues/5412) | Minor | Danfysik | Investigate startup after crash sending wrong setpoints (due to auto-on-off which is now correct). As part of the ticket added more logging to IOC db. |
| [#5381](https://github.com/ISISComputingGroup/IBEX/issues/5381) | Minor | Beckhoff & Oercone | Fixed lua scripting bug occurring in IOCs for Beckhoff and oercone
| [#5268](https://github.com/ISISComputingGroup/IBEX/issues/5268) | Minor | Danfysik PSU | Allow disabling Danfysik PSU auto on/off settings

### Reflectometry server

| Ticket | Type | Change |
| ------ | --- | ------------- |
| [#4331](https://github.com/ISISComputingGroup/IBEX/issues/4331) | Minor | Expose beamline constants as PVs |
| [#3555](https://github.com/ISISComputingGroup/IBEX/issues/3555) | Minor | Reflectometry: Implement global error handler and better feedback |
| [#3535](https://github.com/ISISComputingGroup/IBEX/issues/3535) | Minor | Reflectometry: Improved logging (log all moves) and minor bug fixes|
| [#3897](https://github.com/ISISComputingGroup/IBEX/issues/3897) | Minor | Autosave and restore incoming beam paths in disable mode |
| [#4309](https://github.com/ISISComputingGroup/IBEX/issues/4309) | Minor | Reflectometry: Allow multiple out of beam positions per component
| [#5387](https://github.com/ISISComputingGroup/IBEX/issues/5387) | Patch | Reflectometry: fix bug preventing CTRL-C from killing a script when using the reflectometry perspective.
| [#4967](https://github.com/ISISComputingGroup/IBEX/issues/4967) | Patch | Reflectometry: Improved the overall look and consistency of the reflectometry OPI.

#  IBEX Client

### Configurations

| Ticket | Type  | Change |
| ------ | ----  | ------------- |
| [#5155](https://github.com/ISISComputingGroup/IBEX/issues/5155) | Patch | Edit Configuration dialog: the default synoptic config is now automatically selected |
| [#5136](https://github.com/ISISComputingGroup/IBEX/issues/5136) | Patch | Remove a memory leak that happened every time the configuration dialogue was opened. |
| [#4648](https://github.com/ISISComputingGroup/IBEX/issues/4648) | Patch | Improved the speed of searching for PVs to connect blocks to |
| [#5030](https://github.com/ISISComputingGroup/IBEX/issues/5030) | Minor | Loading config after saving it from `Edit configuration` window
| [#4958](https://github.com/ISISComputingGroup/IBEX/issues/4958) | Minor | Fixed a bug where blocks with Deadbands less than `1e-4` or of the form `Xe-X` can not be saved

### Script Generator
| Ticket | Type  | Change |
| ------ | ----  | ------------- |
| [#5114](https://github.com/ISISComputingGroup/IBEX/issues/5114) | Minor | Show help string as defined in the script definition.
| [#5166](https://github.com/ISISComputingGroup/IBEX/issues/5166) | Minor | Add link to user manual page.
| [#5118](https://github.com/ISISComputingGroup/IBEX/issues/5118) | Minor | Allow scripts to be saved with given name |
| [#5107](https://github.com/ISISComputingGroup/IBEX/issues/5107) | Minor | Allow saving of parameters file, parameters files are also saved alongside any generated script |
| [#5312](https://github.com/ISISComputingGroup/IBEX/issues/5312) | Minor | Add "Clear All" button |
| [#4907](https://github.com/ISISComputingGroup/IBEX/issues/4907) | Minor | Provide default values for new actions in the table |
| [#5090](https://github.com/ISISComputingGroup/IBEX/issues/5090) | Minor | Added tests for the script generator GUI |
| [#5121](https://github.com/ISISComputingGroup/IBEX/issues/5121) | Minor | Can now use TAB to move around the script generator table |
| [#5425](https://github.com/ISISComputingGroup/IBEX/issues/5425) | Minor | Script generator: Can now select where generated scripts are saved |

### Other

| Ticket | Type  | Change |
| ------ | ----  | ------------- |
| [#5116](https://github.com/ISISComputingGroup/IBEX/issues/5116) | Minor | DAE spectra plots display counts/nanosecond for Muons and counts/microsecond for neutrons
| [#5104](https://github.com/ISISComputingGroup/IBEX/issues/5104) | Minor | Voltage limits can now be set via the zero field controller for the Kepco PSUs it is using. |
| [#4951](https://github.com/ISISComputingGroup/IBEX/issues/4951) | Minor | Fixes GUI bug that tick or untick multiple checkboxes when clicking on one after you sort the table |
| [#4291](https://github.com/ISISComputingGroup/IBEX/issues/4291) | Minor | Created Reflectometry Front Panel Perspective |
| [#5063](https://github.com/ISISComputingGroup/IBEX/issues/5063) | Minor | Advanced table of motors can now be shown, includes more information about the motors. |
| [#4732](https://github.com/ISISComputingGroup/IBEX/issues/4732) | Minor | GEM Jaws OPI aspect ratio fix plus limit of travel indicators
| [#5314](https://github.com/ISISComputingGroup/IBEX/issues/5314) | Minor | Indicate on RIKEN front-end when there is a connection problem with the DAQmx.
| [#5084](https://github.com/ISISComputingGroup/IBEX/issues/5084) | Minor | Scripting perspective now gives a confirmation dialog if you are opening multiple scripting windows.
| [#5391](https://github.com/ISISComputingGroup/IBEX/issues/5391) | Patch | Fixed autocomplete for script names in `g.load_script` in the scripting perspective
| [#5146](https://github.com/ISISComputingGroup/IBEX/issues/5146) | Minor | Nicos current script window auto-scrolls to highlighted line |

# genie_python

| Ticket | Type  | Change |
| ------ | ------| ------------- |
| [#5142](https://github.com/ISISComputingGroup/IBEX/issues/5142) | Minor | Add "immediate" option to END and PAUSE commands |
| [#5210](https://github.com/ISISComputingGroup/IBEX/issues/5210) | Patch | Improve the performance of the linter when repeatedly calling `g.load_script()`
| [#5378](https://github.com/ISISComputingGroup/IBEX/issues/5378) | Minor | Added warning if running genie_python in incorrect python version
| [#5431](https://github.com/ISISComputingGroup/IBEX/issues/5431) | Minor | cset has been tidied up internally and no longer queries blockserver for blocknames, meaning there is less to go wrong and potentially giving a speed increase
| [#5401](https://github.com/ISISComputingGroup/IBEX/issues/5401) | Minor | Added the `b` namespace that contains blocknames for autocomplete. See [here](https://github.com/ISISComputingGroup/ibex_user_manual/wiki/Block-names-helper) for how to use.
| [#5210](https://github.com/ISISComputingGroup/IBEX/issues/5210) | Patch | Improve the performance of the linter when repeatedly calling `g.load_script()`
| [#5141](https://github.com/ISISComputingGroup/IBEX/issues/5141) | Minor | Add the ability to prevent a run from beginning by setting begin_precmd with a function that returns a string explaining why not to begin the run. See documentation [here](https://github.com/ISISComputingGroup/ibex_user_manual/wiki/Pre-and-Post-Command-Hooks)
| [#5380](https://github.com/ISISComputingGroup/IBEX/issues/5380) | Minor | Genie python now warns you if you're using cset to wait and you could be waiting for ever. |

# Other

| Ticket | Type  | Change |
| ------ | ------| ------------- |
| [#4892](https://github.com/ISISComputingGroup/IBEX/issues/4892) | Minor | Convert ConfigChecker to Python 3 |
| [#4036](https://github.com/ISISComputingGroup/IBEX/issues/4036) | Minor | Move web dashboard machine to latest Windows version |
| [#4887](https://github.com/ISISComputingGroup/IBEX/issues/4887) | Minor | Convert ScriptServer to Python 3 |
| [#4891](https://github.com/ISISComputingGroup/IBEX/issues/4891) | Minor | Convert GUI build scripts to Python 3 |
| [#5254](https://github.com/ISISComputingGroup/IBEX/issues/5254) | Minor | Fixed issue causing instruments to be running using the python on the share. |
| [#5344](https://github.com/ISISComputingGroup/IBEX/issues/5344) | Patch | Jenkins build status reported on MS Teams |
| [#5164](https://github.com/ISISComputingGroup/IBEX/issues/5164) | Minor | Added check for MUONFE hotfix to install script |
| [#5334](https://github.com/ISISComputingGroup/IBEX/issues/5334) | Minor | Cap the maximum number of threads used by genie_python while waiting for a caput in the channel wrapper used in pycaspy IOCs e.g. the blockserver, reflectometry ioc |
| [#5176](https://github.com/ISISComputingGroup/IBEX/issues/5176) | Minor | Fixes for instrument deploy script |
| [#5339](https://github.com/ISISComputingGroup/IBEX/issues/5339) | Minor | Make off site backup for development files |
| [#4136](https://github.com/ISISComputingGroup/IBEX/issues/4136) | Minor | Removed the block cache. This required a number of changes to how cget/cshow work which should have resulted in a speed up |
| [#5127](https://github.com/ISISComputingGroup/IBEX/issues/5127) | Minor | Wiki Checker: add test for special characters in file names |
| [#5331](https://github.com/ISISComputingGroup/IBEX/issues/5331) | Minor | Disable quick edit in windows in IBEX startup. Should mean that during startup the user can no longer accidentally click in a window which would pauses its execution.

Change Types: 

* Major - Backward compatible breaking change
* Minor - Change in API/functionality
* Patch - Bug fix no change in functionality

# Dependencies

### Server dependencies

what | version | where | last updated/checked
---- | ------- | ----- | --------------------
| `EPICS` | 3.15.5 | server (`EPICS\base\master`) | 2018-06-01 (latest stable)
| `git` | 2.19.1-64 | system | -
| `MySQL` | 8.0.19 | system (`C:\Instrument\Apps\MySQL`) | 2020-01
| `MySQL connector/j` | 8.0.17 | server (`EPICS\ISIS\IocLogServer\master`) | 2019-09
| `Java (OpenJDK) JRE` | 1.8 update 222 | system (`C:\Program Files\AdoptOpenJDK`) | 2019-09
| `ActiveMQ` | 5.15.9 | server (`EPICS\ISIS\ActiveMQ\master`) | 2019-09
| `joda-time` | 2.10.3 | server (`EPICS\ISIS\IocLogServer\master`) | 2019-09
| `seq` epics support module | 2.1.21 | EPICS | out of date there is at least 2.2.5 | - 
| `csm` epics support module | 4-3 | EPICS | out of date there is at least 4-4 | - 
| `asyn` epics support module | 4-38 | EPICS | 2020-02  
| `areaDetector` epics support module | 3-8 | EPICS | 2020-02  
| `sscan` epics support module | 2-11-3 | EPICS | 2020-02  
| `sequencer` epics support module | 2-2-8 | EPICS | 2020-02  

### GUI Dependencies

Dependency | Version | last updated/checked
---- | ------- | --------------------
| `Java` | OpenJDK version 11.0.4 | 2019-09 |
| `maven` | 3.6.2 | 2019-09 |
| `Eclipse RCP` | 4.12 | 2019-09 |
| `CS-Studio` | 4.6 | 2019-09 |
| `MySQL connector/j` | 8.0.17 | 2019-09 |
| `py4j` | 0.10.8 | 2019-09 |
| `tycho` | 1.4 | 2019-09 |
| `jeroMQ` | 0.5.1 | 2019-09 |
| `pydev` | 5.9.2 | 2019-09 |
| `opal` | 1.0.0 | See ticket [#3270](https://github.com/ISISComputingGroup/IBEX/issues/3270) |
| `log4j` | 2.3 | 2019-09 |
| `ActiveMQ` | 5.15.9 | 2019-09 |
| `joda-time` | 2.10.3 | 2019-09 |

### genie_python Dependencies

This list can be generated by running `python -m pip freeze`.

```
argh==0.26.2
astroid==1.6.6
backports-abc==0.5
backports.functools-lru-cache==1.6.1
backports.shutil-get-terminal-size==1.0.0
CaChannel==3.1.2
certifi==2019.11.28
chardet==3.0.4
colorama==0.4.3
configparser==4.0.2
contextlib2==0.6.0.post1
coverage==5.0.3
cycler==0.10.0
decorator==4.4.1
dnspython==1.16.0
docopt==0.6.2
docutils==0.16
enum34==1.1.6
funcsigs==1.0.2
future==0.18.2
futures==3.3.0
gitdb2==2.0.6
GitPython==2.1.14
h5py==2.10.0
idna==2.8
ipython==5.8.0
ipython-genutils==0.2.0
isort==4.3.21
Jinja2==2.11.0
json-rpc==1.13.0
kafka-python==1.4.7
kiwisolver==1.1.0
lazy-object-proxy==1.4.3
ldap3==2.6.1
lewis==1.2.1
lxml==4.4.2
MarkupSafe==1.1.1
matplotlib==2.2.4
mccabe==0.6.1
mock==3.0.5
mysql-connector==2.2.9
mysql-connector-python==8.0.19
nicos-pyctl==1.0
numpy==1.16.5
ode==0.15.2
parameterized==0.7.0
pathlib2==2.3.5
pathtools==0.1.2
pcaspy==0.7.2
pdfrw==0.4
pickleshare==0.7.5
Pillow==6.2.2
ply==3.11
prompt-toolkit==1.0.18
protobuf==3.11.2
psutil==5.6.7
py4j==0.10.9
pyasn1==0.4.8
pyepics==3.4.1
pyfits==3.5
pygame==1.9.6
Pygments==2.5.2
PyHamcrest==1.10.1
pylint==1.9.5
PyOpenGL==3.1.5
pyparsing==2.4.6
PyQt4==4.11.4
pyreadline==2.1
pyserial==3.4
python-dateutil==2.8.1
python-redmine==2.2.1
pytz==2019.3
pywin32==218
PyYAML==5.3
pyzmq==18.1.1
reportlab==3.5.34
requests==2.22.0
rsa==4.0
rst2pdf==0.96
scandir==1.10.0
scanf==1.5.2
scipy==1.2.2
semantic-version==2.8.4
simplegeneric==0.8.1
singledispatch==3.4.0.3
six==1.14.0
smartypants==2.0.1
smmap2==2.0.5
stomp.py==4.1.22
tornado==5.1.1
traitlets==4.3.3
Unidecode==1.1.1
unittest-xml-reporting==2.5.2
urllib3==1.25.8
watchdog==0.9.0
wcwidth==0.1.8
win-unicode-console==0.5
wrapt==1.11.2
```
