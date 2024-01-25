Welcome to the IBEX _(ˈaɪbɛks)_ wiki!  

These pages are used to document information about the IBEX project (formerly known as the Instrument Control Project) at ISIS.  If you are looking for information about developing for or with IBEX, please consult the [IBEX Developer's Manual](https://github.com/ISISComputingGroup/ibex_developers_manual/wiki).  If you are looking for the IBEX user manual or related end-user documentation, please consult the [IBEX User Manual](https://github.com/ISISComputingGroup/ibex_user_manual/wiki).

<a name="tocContents"></a>
## Contents and Links
1. [Project Vision](#tocVision)
1. [Future Ideas](#tocFutureIdeas)
1. [Instrument Migration Plan](#instrument-migration-plan)
1. [Instrument Network Summary](#instrument-network-summary)
1. [Instrument Information](#tocInstrumentInfo)
1. [Releases](#tocReleases)
1. [Instrument Demos](Timetable-for-Instrument-Demos)
1. [Instrument Control Drop in Session](Instrument-Control-Drop-in-Session)
1. [Information about Specific Instrument Devices](#tocSpecificDevices)
1. [Short Description of IBEX (for inclusion in papers)](Short-Description-of-IBEX-(for-inclusion-in-papers))
1. [Pending Tasks](Pending-Tasks)

<a name="tocVision"></a>
## Project Vision ##
Please see readme.md<br>
[Return to Contents](#tocContents)

<a name="tocFutureIdeas"></a>
## Future Ideas ##
The [[Future Ideas|Future-Ideas]] page collects ideas, suggestions and discussion points for things we might do in the future.  Please add your own ideas as well as your comments, observations & suggestions for ideas proposed by others.<br>
[Return to Contents](#tocContents)

<a name="tocMigrationPlan"></a>
## Instrument Migration Plan ##
This is available on the internal ISIS Projects SharePoint site for the Instrument Control Project.<br>
[Return to Contents](#tocContents)

<a name="tocNetworkSummary"></a>
## Instrument Network Summary
The [[Instrument Network Summary|Instrument-Network Summary]] page summarises information about the network on each instrument (e.g. is the network private).<br>
[Return to Contents](#tocContents)

<a name="tocInstrumentInfo"></a>
## Instrument Information / Hotfixes
IBEX is all about controlling instruments.  In this section we document information about individual instruments.  IBEX is expected to provide support for the instruments described below.

**Live version numbers can be found [here](http://beamlog.nd.rl.ac.uk/inst_summary.xml)**

[Release Group](Release-Group) | Instrument Details | Notes / hotfixes
----- | ------------------ | -----------------------
B | [ALF](https://github.com/ISISComputingGroup/ibex_developers_manual/wiki/ALF-Instrument-Details) |  |
A | [CRISP](https://github.com/ISISComputingGroup/ibex_developers_manual/wiki/CRISP-Instrument-Details) | Reflectometry Perspective unhidden in client |
A | [DETMON](https://github.com/ISISComputingGroup/ibex_developers_manual/wiki/DETMON-Instrument-Details) | |
A | [EMMA](https://github.com/ISISComputingGroup/ibex_developers_manual/wiki/EMMA-Instrument-Details) |  |
B | [EMU](https://github.com/ISISComputingGroup/ibex_developers_manual/wiki/EMU-Instrument-Details) |  |
A | [ENGINX](https://github.com/ISISComputingGroup/ibex_developers_manual/wiki/ENGIN-X-Instrument-Details) | |
A | [ENGINX_SETUP](https://github.com/ISISComputingGroup/ibex_developers_manual/wiki/ENGIN-X-Instrument-Details) | |
A | [GEM](https://github.com/ISISComputingGroup/ibex_developers_manual/wiki/GEM-Instrument-Details) |  |
A | [HRPD](https://github.com/ISISComputingGroup/ibex_developers_manual/wiki/HRPD-Instrument-Details) | |
A | HRPD_SETUP |  |
A | [IMAT](https://github.com/ISISComputingGroup/ibex_developers_manual/wiki/IMAT-Instrument-Details) | |
A | [INES](https://github.com/ISISComputingGroup/ibex_developers_manual/wiki/INES-Instrument-Details) | |
A | [INTER](https://github.com/ISISComputingGroup/ibex_developers_manual/wiki/INTER-Instrument-Details) | [#8061](https://github.com/ISISComputingGroup/IBEX/issues/8061)<br>[#8063](https://github.com/ISISComputingGroup/IBEX/issues/8063) https://github.com/ISISComputingGroup/IBEX/issues/8091 https://github.com/ISISComputingGroup/IBEX/issues/8039 https://github.com/ISISComputingGroup/EPICS-motorExtensions/pull/61 |
B | [IRIS](https://github.com/ISISComputingGroup/ibex_developers_manual/wiki/IRIS-Instrument-Details) | | 
B | IRIS_SETUP | | 
A | [LARMOR](https://github.com/ISISComputingGroup/ibex_developers_manual/wiki/LARMOR-Instrument-Details) | Python overlay from `\\isis\inst$\Kits$\CompGroup\ICP\TomWillemsen\Python_3.10.6_tk_overlay` |
B | [LET](https://github.com/ISISComputingGroup/ibex_developers_manual/wiki/LET-Instrument-Details) | [CRYOSMS opi fixes](https://github.com/ISISComputingGroup/ibex_gui/pull/1438) & CRYOSMS IOC reverted to previous version on LET (from backup). Cryosms backups also available at `\\isis\inst$\Kits$\CompGroup\ICP\TomWillemsen\LET_cryosms_backup`.|
A | [LOQ](https://github.com/ISISComputingGroup/ibex_developers_manual/wiki/LOQ-Instrument-Details) | `uk.ac.stfc.isis.ibex.preferences/show_values_of_invalid_blocks=true` in GUI `plugins\uk.ac.stfc.isis.ibex.e4.client_12.0.2\plugin_customization.ini` |
B | [MAPS](https://github.com/ISISComputingGroup/ibex_developers_manual/wiki/MAPS-Instrument-Details) | |
B | [MARI](https://github.com/ISISComputingGroup/ibex_developers_manual/wiki/MARI-Instrument-Details) | |
B | [MERLIN](https://github.com/ISISComputingGroup/ibex_developers_manual/wiki/MERLIN-Instrument-Details) | https://github.com/ISISComputingGroup/IBEX/issues/7820 https://github.com/ISISComputingGroup/ibex_gui/pull/1599 |
B | [MUONFE](https://github.com/ISISComputingGroup/ibex_developers_manual/wiki/MUON-Front-End-Instrument-Details) | |
B | [MUSR](https://github.com/ISISComputingGroup/ibex_developers_manual/wiki/MUSR-Instrument-Details) | |
B | [NIMROD](https://github.com/ISISComputingGroup/ibex_developers_manual/wiki/NIMROD-Instrument-Details) | |
B | [OSIRIS](https://github.com/ISISComputingGroup/ibex_developers_manual/wiki/OSIRIS-Instrument-Details) | |
B | [PEARL](https://github.com/ISISComputingGroup/ibex_developers_manual/wiki/PEARL-Instrument-Details) | https://github.com/ISISComputingGroup/EPICS-Dhp30330/pull/3 https://github.com/ISISComputingGroup/IBEX/issues/8078 https://github.com/ISISComputingGroup/IBEX/issues/8030 https://github.com/ISISComputingGroup/IBEX/issues/8070 https://github.com/ISISComputingGroup/IBEX/issues/6048 https://github.com/ISISComputingGroup/EPICS-galil/commit/2c4a1101993b8d52bbf147ca85377710477cddff
https://github.com/ISISComputingGroup/IBEX/issues/8182 |
B | PEARL_SETUP | https://github.com/ISISComputingGroup/IBEX/issues/7966 |
A | [POLARIS](https://github.com/ISISComputingGroup/ibex_developers_manual/wiki/POLARIS-Instrument-Details) | |
A | [POLREF](https://github.com/ISISComputingGroup/ibex_developers_manual/wiki/POLREF-Instrument-Details) | |
B | [RIKENFE](https://github.com/ISISComputingGroup/ibex_developers_manual/wiki/RIKEN-Front-End-Instrument-Details) | [Separator Tuning Trace Update OPI (might be in release 13.0.1)](https://github.com/ISISComputingGroup/IBEX/issues/8002) <br/> RKNMNTR IOC and OPI for calibrated magnet temperatures [#7975](https://github.com/ISISComputingGroup/IBEX/issues/7975) [#8060](https://github.com/ISISComputingGroup/IBEX/issues/8060) <br/> genie_python load error fixed [#8098](https://github.com/ISISComputingGroup/IBEX/issues/8098) status of proper fix: [#8099](https://github.com/ISISComputingGroup/IBEX/issues/8099) |
B | [SANDALS](https://github.com/ISISComputingGroup/ibex_developers_manual/wiki/SANDALS-Instrument-Details) | https://github.com/ISISComputingGroup/IBEX/issues/8000 https://github.com/ISISComputingGroup/IBEX/issues/8052 https://github.com/ISISComputingGroup/IBEX/issues/8050 https://github.com/ISISComputingGroup/IBEX/issues/8039 https://github.com/ISISComputingGroup/IBEX/issues/8037 |
A |[SANS2D](https://github.com/ISISComputingGroup/ibex_developers_manual/wiki/SANS2D-Instrument-Details) | https://github.com/ISISComputingGroup/EPICS-motorExtensions/pull/51/files, also latest ibex GUI from master for wiring table performance, and updated `Lib/site-packages/genie_python/matplotlib_backend/ibex_websocket_backend.py` for plotting |
B | SELAB |  |  
B | SELAB2 |  |  
B | SOFTMAT |   |
B | [TOSCA](https://github.com/ISISComputingGroup/ibex_developers_manual/wiki/TOSCA-Instrument-Details) | |
B | [VESUVIO](https://github.com/ISISComputingGroup/ibex_developers_manual/wiki/VESUVIO-Instrument-Details)  | |
A | [WISH](https://github.com/ISISComputingGroup/ibex_developers_manual/wiki/WISH-Instrument-Details) | [IPS-controlled cryomagnet non-persistent mode fix](https://github.com/ISISComputingGroup/IBEX/issues/6891) ; [strain cell equipment](https://github.com/ISISComputingGroup/IBEX/issues/7717) |
A | WISH_SETUP | [strain cell equipment](https://github.com/ISISComputingGroup/IBEX/issues/7717) | 
A | [ZOOM](https://github.com/ISISComputingGroup/ibex_developers_manual/wiki/ZOOM-Instrument-Details) | |
B | DCLAB |  |
**TEST** |||
. | DEMO                     || 
. | SCIDEMO                  ||  
. | NDXTEST1                  | config not pushed to git |
. | NDXTEST2                  | config not pushed to git |
. | MOTION                   ||
**Part Running (Mini-inst)** |||
1 | [HIFI_CRYOMAG](https://github.com/ISISComputingGroup/ibex_developers_manual/wiki/HIFI_CRYOMAG-Instrument-Details) | |
A | [OFFSPEC](OFFSPEC-Instrument-Details)            |  (mini-inst) running ISISDAE, SECI2IBEX, JSCO4180_01.  [#4720](https://github.com/ISISComputingGroup/IBEX/issues/4720). When migrating check isisicp doesn't [take lots of memory](https://github.com/ISISComputingGroup/ibex_developers_manual/wiki/DAE-Trouble-Shooting#isisicpexe-keeps-allocating-4gb-of-memory-and-then-releasing-it) |
. | [SURF](https://github.com/ISISComputingGroup/ibex_developers_manual/wiki/SURF-Instrument-Details) |  |
. | [SXD](https://github.com/ISISComputingGroup/ibex_developers_manual/wiki/SXD-Instrument-Details) |  (mini-inst) running ATTOCUBE.  When migrating check isisicp doesn't [take lots of memory](https://github.com/ISISComputingGroup/ibex_developers_manual/wiki/DAE-Trouble-Shooting#isisicpexe-keeps-allocating-4gb-of-memory-and-then-releasing-it) |
A | [ENGINX_STRESS1](https://github.com/ISISComputingGroup/ibex_developers_manual/wiki/ENGIN-X-Instrument-Details#noteStressRig)     |  |
**Part Running (Just small parts)** |||
. | IMAT-UCB |  running pixelman |    
**Not Running** |||
. | [CHIPIR](https://github.com/ISISComputingGroup/ibex_developers_manual/wiki/CHIPIR-Instrument-Details) | Check isisicp doesn't [take lots of memory](https://github.com/ISISComputingGroup/ibex_developers_manual/wiki/DAE-Trouble-Shooting#isisicpexe-keeps-allocating-4gb-of-memory-and-then-releasing-it) |

[Return to Contents](#tocContents)

<a name="tocReleases"></a>
## Releases ##

See [here](https://github.com/ISISComputingGroup/IBEX/blob/master/docs/all-releases.md).
Which is also linked from readme.md

[Return to Contents](#tocContents)

<a name="tocSprintDemos"></a>

<a name="tocSpecificDevices"></a>
## Information about Specific Instrument Devices ##
In this section we document information about specific devices attached to individual instruments.

1. [Two Tier Sample Changer](https://github.com/ISISComputingGroup/IBEX/wiki/TwoTierSampleChanger)
1. [Motion Control: Set Points & Limits](https://github.com/ISISComputingGroup/IBEX/wiki/Motion-Control)
1. [ALF Goniometer Axes](https://github.com/ISISComputingGroup/IBEX/wiki/ALF-Goniometer-Axes)

[Return to Contents](#tocContents)