Welcome to the IBEX _(ˈaɪbɛks)_ wiki!  

These pages are used to document information about the IBEX project (formerly known as the Instrument Control Project) at ISIS.  If you are looking for information about developing for or with IBEX, please consult the [IBEX Developer's Manual](https://github.com/ISISComputingGroup/ibex_developers_manual/wiki).  If you are looking for the IBEX user manual or related end-user documentation, please consult the [IBEX User Manual](https://github.com/ISISComputingGroup/ibex_user_manual/wiki).

<a name="tocContents"></a>
## Contents and Links
1. [Project Vision](#tocVision)
1. [Future Ideas](#tocFutureIdeas)
1. [Instrument Migration Plan](#instrument-migration-plan)
1. [Instrument Information](#tocInstrumentInfo)
1. [Releases](#tocReleases)
1. [Instrument Demos](Timetable-for-Instrument-Demos)
1. [Instrument Control Drop in Session](Instrument-Control-Drop-in-Session)
1. [Information about Specific Instrument Devices](#tocSpecificDevices)
1. [Short Description of IBEX (for inclusion in papers)](Short-Description-of-IBEX-(for-inclusion-in-papers))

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

<a name="tocInstrumentInfo"></a>
## Instrument Information / Hotfixes
IBEX is all about controlling instruments.  In this section we document information about individual instruments.  IBEX is expected to provide support for the instruments described below.

**Live version numbers can be found [here](http://beamlog.nd.rl.ac.uk/inst_summary.xml)**

[Release Group](Release-Group) | Instrument Details | Notes / hotfixes
----- | ------------------ | -----------------------
B | [ALF](https://isiscomputinggroup.github.io/ibex_developers_manual/processes/instrument_details/ALF-Instrument-Details) |  |
B | [CHRONUS](https://isiscomputinggroup.github.io/ibex_developers_manual/processes/instrument_details/CHRONUS-Instrument-Details) | [#8357](https://github.com/ISISComputingGroup/IBEX/issues/8357), https://github.com/ISISComputingGroup/EPICS-HVCAENx527/pull/17 |
B | [ARGUS](https://isiscomputinggroup.github.io/ibex_developers_manual/processes/instrument_details/ARGUS-Instrument-Details) | |
A | [CRISP](https://isiscomputinggroup.github.io/ibex_developers_manual/processes/instrument_details/CRISP-Instrument-Details) | |
A | [DETMON](https://isiscomputinggroup.github.io/ibex_developers_manual/processes/instrument_details/DETMON-Instrument-Details) | |
A | [EMMA](https://isiscomputinggroup.github.io/ibex_developers_manual/processes/instrument_details/EMMA-Instrument-Details) |  |
B | [EMU](https://isiscomputinggroup.github.io/ibex_developers_manual/processes/instrument_details/EMU-Instrument-Details) | |
A | [ENGINX](https://isiscomputinggroup.github.io/ibex_developers_manual/processes/instrument_details/ENGIN-X-Instrument-Details) | |
A | [ENGINX_SETUP](https://isiscomputinggroup.github.io/ibex_developers_manual/processes/instrument_details/ENGIN-X-Instrument-Details) | |
A | [GEM](https://isiscomputinggroup.github.io/ibex_developers_manual/processes/instrument_details/GEM-Instrument-Details) |  |
B | [HIFI](https://isiscomputinggroup.github.io/ibex_developers_manual/processes/instrument_details/HIFI-Instrument-Details) | |
A | [HRPD](https://isiscomputinggroup.github.io/ibex_developers_manual/processes/instrument_details/HRPD-Instrument-Details) | |
A | HRPD_SETUP |  |
A | [IMAT](https://isiscomputinggroup.github.io/ibex_developers_manual/processes/instrument_details/IMAT-Instrument-Details) | |
A | [INES](https://isiscomputinggroup.github.io/ibex_developers_manual/processes/instrument_details/INES-Instrument-Details) | |
A | [INTER](https://isiscomputinggroup.github.io/ibex_developers_manual/processes/instrument_details/INTER-Instrument-Details) | https://github.com/ISISComputingGroup/IBEX/issues/8673 |
B | [IRIS](https://isiscomputinggroup.github.io/ibex_developers_manual/processes/instrument_details/IRIS-Instrument-Details) | | 
B | IRIS_SETUP | | 
A | [LARMOR](https://isiscomputinggroup.github.io/ibex_developers_manual/processes/instrument_details/LARMOR-Instrument-Details) | Python overlay from `\\isis\inst$\Kits$\CompGroup\ICP\TomWillemsen\Python_3.10.6_tk_overlay` |
B | [LET](https://isiscomputinggroup.github.io/ibex_developers_manual/processes/instrument_details/LET-Instrument-Details) | [CRYOSMS opi fixes](https://github.com/ISISComputingGroup/ibex_gui/pull/1438) & CRYOSMS IOC reverted to previous version on LET (from backup). Cryosms backups also available at `\\isis\inst$\Kits$\CompGroup\ICP\TomWillemsen\LET_cryosms_backup`.|
A | [LOQ](https://isiscomputinggroup.github.io/ibex_developers_manual/processes/instrument_details/LOQ-Instrument-Details) | `uk.ac.stfc.isis.ibex.preferences/show_values_of_invalid_blocks=true` in GUI `plugins\uk.ac.stfc.isis.ibex.e4.client_12.0.2\plugin_customization.ini` |
B | [MAPS](https://isiscomputinggroup.github.io/ibex_developers_manual/processes/instrument_details/MAPS-Instrument-Details) | |
B | [MARI](https://isiscomputinggroup.github.io/ibex_developers_manual/processes/instrument_details/MARI-Instrument-Details) | |
B | [MERLIN](https://isiscomputinggroup.github.io/ibex_developers_manual/processes/instrument_details/MERLIN-Instrument-Details) | https://github.com/ISISComputingGroup/IBEX/issues/7820 https://github.com/ISISComputingGroup/ibex_gui/pull/1599 |
B | [MUONFE](https://isiscomputinggroup.github.io/ibex_developers_manual/processes/instrument_details/MUON-Front-End-Instrument-Details) | https://github.com/ISISComputingGroup/IBEX/issues/8222 |
B | [MUSR](https://isiscomputinggroup.github.io/ibex_developers_manual/processes/instrument_details/MUSR-Instrument-Details) | |
B | [MUX](https://isiscomputinggroup.github.io/ibex_developers_manual/processes/instrument_details/MUX-Instrument-Details) | |
B | [NIMROD](https://isiscomputinggroup.github.io/ibex_developers_manual/processes/instrument_details/NIMROD-Instrument-Details) | https://github.com/ISISComputingGroup/IBEX/issues/8504 |
A | [OFFSPEC](OFFSPEC-Instrument-Details)            |  https://github.com/ISISComputingGroup/EPICS-refl/pull/60 |
B | [OSIRIS](https://isiscomputinggroup.github.io/ibex_developers_manual/processes/instrument_details/OSIRIS-Instrument-Details) | |
B | [PEARL](https://isiscomputinggroup.github.io/ibex_developers_manual/processes/instrument_details/PEARL-Instrument-Details) | https://github.com/ISISComputingGroup/IBEX/issues/8218 https://github.com/ISISComputingGroup/IBEX/issues/8244 |
B | PEARL_SETUP | |
A | [POLARIS](https://isiscomputinggroup.github.io/ibex_developers_manual/processes/instrument_details/POLARIS-Instrument-Details) | |
A | [POLREF](https://isiscomputinggroup.github.io/ibex_developers_manual/processes/instrument_details/POLREF-Instrument-Details) | |
B | [RIKENFE](https://isiscomputinggroup.github.io/ibex_developers_manual/processes/instrument_details/RIKEN-Front-End-Instrument-Details) | [Separator Tuning Trace Update OPI (might be in release 13.0.1)](https://github.com/ISISComputingGroup/IBEX/issues/8002) <br/> RKNMNTR IOC and OPI for calibrated magnet temperatures [#7975](https://github.com/ISISComputingGroup/IBEX/issues/7975) [#8060](https://github.com/ISISComputingGroup/IBEX/issues/8060) <br/> genie_python load error fixed [#8098](https://github.com/ISISComputingGroup/IBEX/issues/8098) status of proper fix: [#8099](https://github.com/ISISComputingGroup/IBEX/issues/8099) |
A | R79 Lab A | |
A | R79 Lab B | |
B | [SANDALS](https://isiscomputinggroup.github.io/ibex_developers_manual/processes/instrument_details/SANDALS-Instrument-Details) | https://github.com/ISISComputingGroup/IBEX/issues/8000 https://github.com/ISISComputingGroup/IBEX/issues/8052 https://github.com/ISISComputingGroup/IBEX/issues/8050 https://github.com/ISISComputingGroup/IBEX/issues/8039 https://github.com/ISISComputingGroup/IBEX/issues/8037 |
A |[SANS2D](https://isiscomputinggroup.github.io/ibex_developers_manual/processes/instrument_details/SANS2D-Instrument-Details) | |
B | SELAB |  |  
B | SELAB2 |  |  
B | SOFTMAT |   |
A | [SURF](https://isiscomputinggroup.github.io/ibex_developers_manual/processes/instrument_details/SURF-Instrument-Details) |  |
B | [TOSCA](https://isiscomputinggroup.github.io/ibex_developers_manual/processes/instrument_details/TOSCA-Instrument-Details) | |
B | [VESUVIO](https://isiscomputinggroup.github.io/ibex_developers_manual/processes/instrument_details/VESUVIO-Instrument-Details)  | |
A | [WISH](https://isiscomputinggroup.github.io/ibex_developers_manual/processes/instrument_details/WISH-Instrument-Details) | |
A | WISH_SETUP | | 
A | [ZOOM](https://isiscomputinggroup.github.io/ibex_developers_manual/processes/instrument_details/ZOOM-Instrument-Details) | |
B | DCLAB |  |
**TEST** |||
. | DEMO                     || 
. | SCIDEMO                  ||  
. | NDXTEST1                  | config not pushed to git |
. | NDXTEST2                  | config not pushed to git |
. | MOTION                   ||
**Part Running (Mini-inst)** |||
1 | [HIFI_CRYOMAG](https://isiscomputinggroup.github.io/ibex_developers_manual/processes/instrument_details/HIFI_CRYOMAG-Instrument-Details) | |
. | [SXD](https://isiscomputinggroup.github.io/ibex_developers_manual/processes/instrument_details/SXD-Instrument-Details) |  (mini-inst) running ATTOCUBE.  When migrating check isisicp doesn't [take lots of memory](https://github.com/ISISComputingGroup/ibex_developers_manual/wiki/DAE-Trouble-Shooting#isisicpexe-keeps-allocating-4gb-of-memory-and-then-releasing-it) |
A | [ENGINX_STRESS1](https://isiscomputinggroup.github.io/ibex_developers_manual/processes/instrument_details/ENGIN-X-Instrument-Details#noteStressRig)     |  |
**Part Running (Just small parts)** |||
. | IMAT-UCB |  running pixelman |    
**Not Running** |||
. | [CHIPIR](https://isiscomputinggroup.github.io/ibex_developers_manual/processes/instrument_details/CHIPIR-Instrument-Details) | Check isisicp doesn't [take lots of memory](https://github.com/ISISComputingGroup/ibex_developers_manual/wiki/DAE-Trouble-Shooting#isisicpexe-keeps-allocating-4gb-of-memory-and-then-releasing-it) |

[Return to Contents](#tocContents)

<a name="tocReleases"></a>
## Releases ##

See [here](https://github.com/ISISComputingGroup/IBEX/blob/master/docs/all-releases.md).
Which is also linked from readme.md

[Return to Contents](#tocContents)

<a name="tocSprintDemos"></a>

<a name="tocSpecificDevices"></a>
## Information about Specific Instrument Devices ##
We document information about specific devices attached to individual instruments [in the developer's manual](https://isiscomputinggroup.github.io/ibex_developers_manual/Specific-IOCs.html)

[Return to Contents](#tocContents)