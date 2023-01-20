Welcome to the IBEX wiki!  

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

Live version numbers can be found [here](http://beamlog.nd.rl.ac.uk/inst_summary.xml)

[Release Group](Release-Group) | Instrument Details | Previously Running | Currently Running  | Notes / hotfixes
----- | ------------------ | -----------------------|----------------------- | -------------
B | [ALF](https://github.com/ISISComputingGroup/ibex_developers_manual/wiki/ALF-Instrument-Details)                  |[7.1.0](https://github.com/ISISComputingGroup/IBEX/blob/master/release_notes/Release-Notes-v7.1.0.md) | [11.1.0](https://github.com/ISISComputingGroup/IBEX/blob/master/release_notes/ReleaseNotes_v11.1.0.md)  |  |
A | [CRISP](https://github.com/ISISComputingGroup/ibex_developers_manual/wiki/CRISP-Instrument-Details)             || [11.1.0](https://github.com/ISISComputingGroup/IBEX/blob/master/release_notes/ReleaseNotes_v11.1.0.md) | Reflectometry Perspective unhidden in client |
A | [DETMON](https://github.com/ISISComputingGroup/ibex_developers_manual/wiki/DETMON-Instrument-Details)             || [7.4.0](https://github.com/ISISComputingGroup/IBEX/blob/master/release_notes/Release-Notes-v7.4.0.md) | IBEX is installed, need to complete [#4178](https://github.com/ISISComputingGroup/IBEX/issues/4178) <br/> [#4393](https://github.com/ISISComputingGroup/IBEX/issues/4393) <br/> [#4182](https://github.com/ISISComputingGroup/IBEX/issues/4182)<br/>[#6394](https://github.com/ISISComputingGroup/IBEX/issues/6394)|
A | [EMMA](https://github.com/ISISComputingGroup/ibex_developers_manual/wiki/EMMA-Instrument-Details)                 | [7.4.0](https://github.com/ISISComputingGroup/IBEX/blob/master/release_notes/Release-Notes-v7.4.0.md)| [11.1.0](https://github.com/ISISComputingGroup/IBEX/blob/master/release_notes/ReleaseNotes_v11.1.0.md) |  |
B | [EMU](https://github.com/ISISComputingGroup/ibex_developers_manual/wiki/EMU-Instrument-Details) || [11.1.0](https://github.com/ISISComputingGroup/IBEX/blob/master/release_notes/ReleaseNotes_v11.1.0.md) | [#7415](https://github.com/ISISComputingGroup/IBEX/issues/7415) [#6947](https://github.com/ISISComputingGroup/IBEX/issues/6947) |
A | [ENGINX](https://github.com/ISISComputingGroup/ibex_developers_manual/wiki/ENGIN-X-Instrument-Details)            | [7.1.0](https://github.com/ISISComputingGroup/IBEX/blob/master/release_notes/Release-Notes-v7.1.0.md) | [11.1.0](https://github.com/ISISComputingGroup/IBEX/blob/master/release_notes/ReleaseNotes_v11.1.0.md) | |
A | [ENGINX_SETUP](https://github.com/ISISComputingGroup/ibex_developers_manual/wiki/ENGIN-X-Instrument-Details)      | [7.1.0](https://github.com/ISISComputingGroup/IBEX/blob/master/release_notes/Release-Notes-v7.1.0.md)| [11.1.0](https://github.com/ISISComputingGroup/IBEX/blob/master/release_notes/ReleaseNotes_v11.1.0.md) | |
A | [GEM](https://github.com/ISISComputingGroup/ibex_developers_manual/wiki/GEM-Instrument-Details)                   |[7.0.0](https://github.com/ISISComputingGroup/IBEX/blob/master/release_notes/Release-Notes-v7.0.0.md)| [11.1.0](https://github.com/ISISComputingGroup/IBEX/blob/master/release_notes/ReleaseNotes_v11.1.0.md) |  |
A | [HRPD](https://github.com/ISISComputingGroup/ibex_developers_manual/wiki/HRPD-Instrument-Details)                 | [7.1.0](https://github.com/ISISComputingGroup/IBEX/blob/master/release_notes/Release-Notes-v7.1.0.md) | [11.1.0](https://github.com/ISISComputingGroup/IBEX/blob/master/release_notes/ReleaseNotes_v11.1.0.md) | |
A | HRPD_SETUP                 || [7.1.0](https://github.com/ISISComputingGroup/IBEX/blob/master/release_notes/Release-Notes-v7.1.0.md) | [#5342](https://github.com/ISISComputingGroup/IBEX/issues/5342) |
A | [IMAT](https://github.com/ISISComputingGroup/ibex_developers_manual/wiki/IMAT-Instrument-Details)                 | [9.0.0](https://github.com/ISISComputingGroup/IBEX/blob/master/release_notes/Release-Notes-v9.0.0.md)| [10.0.0](https://github.com/ISISComputingGroup/IBEX/blob/master/release_notes/ReleaseNotes_v10.0.0.md) | [axes.cmd fix](https://github.com/ISISComputingGroup/IBEX/issues/6997) [TCIOC scan rate fix](https://github.com/ISISComputingGroup/EPICS-ioc/pull/672) |
A | [INES](https://github.com/ISISComputingGroup/ibex_developers_manual/wiki/INES-Instrument-Details)               |[11.1.0](https://github.com/ISISComputingGroup/IBEX/blob/master/release_notes/ReleaseNotes_v11.1.0.md)| [12.0.1](https://github.com/ISISComputingGroup/IBEX/blob/master/release_notes/Release-Notes-v12.0.1.md) | |
A | [INTER](https://github.com/ISISComputingGroup/ibex_developers_manual/wiki/INTER-Instrument-Details)             || [10.0.0](https://github.com/ISISComputingGroup/IBEX/blob/master/release_notes/ReleaseNotes_v10.0.0.md) | Reflectometry Perspective unhidden in client<br/>[#7026](https://github.com/ISISComputingGroup/IBEX/issues/7026) |
B | [IRIS](https://github.com/ISISComputingGroup/ibex_developers_manual/wiki/IRIS-Instrument-Details)                 |[7.4.0](https://github.com/ISISComputingGroup/IBEX/blob/master/release_notes/Release-Notes-v7.4.0.md)| [11.1.0](https://github.com/ISISComputingGroup/IBEX/blob/master/release_notes/Release-Notes-v11.1.0.md) | | 
B | IRIS_SETUP || [11.1.0](https://github.com/ISISComputingGroup/IBEX/blob/master/release_notes/Release-Notes-v11.1.0.md) | |
A | [LARMOR](https://github.com/ISISComputingGroup/ibex_developers_manual/wiki/LARMOR-Instrument-Details)             |[9.0.0](https://github.com/ISISComputingGroup/IBEX/blob/master/release_notes/Release-Notes-v9.0.0.md)| [10.0.0](https://github.com/ISISComputingGroup/IBEX/blob/master/release_notes/ReleaseNotes_v10.0.0.md) | [axes.cmd fix](https://github.com/ISISComputingGroup/IBEX/issues/6997) [TCIOC scan rate fix](https://github.com/ISISComputingGroup/EPICS-ioc/pull/672) |
B | [LET](https://github.com/ISISComputingGroup/ibex_developers_manual/wiki/LET-Instrument-Details) | [7.4.0](https://github.com/ISISComputingGroup/IBEX/blob/master/release_notes/Release-Notes-v7.4.0.md) | [10.0.0](https://github.com/ISISComputingGroup/IBEX/blob/master/release_notes/ReleaseNotes_v10.0.0.md) | [#7019 rename ORC program in Galil code](https://github.com/ISISComputingGroup/IBEX/issues/7019) <br/> CRYOSMS code: all compiled and waiting for you to copy into the relevant places from public shares/LET after  deploying. Readme in that folder if you're lost.|
A | [LOQ](https://github.com/ISISComputingGroup/ibex_developers_manual/wiki/LOQ-Instrument-Details)                   |[11.1.0](https://github.com/ISISComputingGroup/IBEX/blob/master/release_notes/Release-Notes-v11.1.0.md) | [12.0.1](https://github.com/ISISComputingGroup/IBEX/blob/master/release_notes/Release-Notes-v12.0.1.md) |  |
B | [MAPS](https://github.com/ISISComputingGroup/ibex_developers_manual/wiki/MAPS-Instrument-Details) | [7.1.0](https://github.com/ISISComputingGroup/IBEX/blob/master/release_notes/Release-Notes-v7.1.0.md) | [11.1.0](https://github.com/ISISComputingGroup/IBEX/blob/master/release_notes/ReleaseNotes_v11.1.0.md) | |
B | [MARI](https://github.com/ISISComputingGroup/ibex_developers_manual/wiki/MARI-Instrument-Details)               || [11.1.0](https://github.com/ISISComputingGroup/IBEX/blob/master/release_notes/ReleaseNotes_v11.1.0.md) | |
B | [MERLIN](https://github.com/ISISComputingGroup/ibex_developers_manual/wiki/MERLIN-Instrument-Details)             || [11.1.0](https://github.com/ISISComputingGroup/IBEX/blob/master/release_notes/ReleaseNotes_v11.1.0.md) | |
B | [MUONFE](https://github.com/ISISComputingGroup/ibex_developers_manual/wiki/MUON-Front-End-Instrument-Details)     | [7.1.0](https://github.com/ISISComputingGroup/IBEX/blob/master/release_notes/Release-Notes-v7.1.0.md) | [11.1.0](https://github.com/ISISComputingGroup/IBEX/blob/master/release_notes/ReleaseNotes_v11.1.0.md) | Need to apply `visa64.dll` fix as per [DAE IOC cannot start ISISICP](https://github.com/ISISComputingGroup/ibex_developers_manual/wiki/DAE-Trouble-Shooting#dae-ioc-cannot-start-isisicp)  |
B |[MUSR](https://github.com/ISISComputingGroup/ibex_developers_manual/wiki/MUSR-Instrument-Details ) || [7.4.1](https://github.com/ISISComputingGroup/IBEX/blob/master/release_notes/Release-Notes-v7.4.1.md) | HOTFIX - changed (generated) `zfcntrl.db` to autosave `autofeedback` mode. Autosave and limits on setpoints, configurable stability tolerance on [thurlby](https://github.com/ISISComputingGroup/IBEX/issues/6397)<br/>[CAEN channel names fix](https://github.com/ISISComputingGroup/IBEX/issues/6403)<br/>[TRITON Channel poll rate fix](https://github.com/ISISComputingGroup/IBEX/issues/6484) |
B | [NIMROD](https://github.com/ISISComputingGroup/ibex_developers_manual/wiki/NIMROD-Instrument-Details) | [10.0.0](https://github.com/ISISComputingGroup/IBEX/blob/master/release_notes/ReleaseNotes_v10.0.0.md) | [12.0.1](https://github.com/ISISComputingGroup/IBEX/blob/master/release_notes/Release-Notes-v12.0.1.md) | |
B | [OSIRIS](https://github.com/ISISComputingGroup/ibex_developers_manual/wiki/OSIRIS-Instrument-Details)           | [7.4.0](https://github.com/ISISComputingGroup/IBEX/blob/master/release_notes/Release-Notes-v7.4.0.md) | [11.1.0](https://github.com/ISISComputingGroup/IBEX/blob/master/release_notes/ReleaseNotes_v11.1.0.md) | |
A | [POLARIS](https://github.com/ISISComputingGroup/ibex_developers_manual/wiki/POLARIS-Instrument-Details)           | [7.1.0](https://github.com/ISISComputingGroup/IBEX/blob/master/release_notes/Release-Notes-v7.1.0.md) | [11.1.0](https://github.com/ISISComputingGroup/IBEX/blob/master/release_notes/ReleaseNotes_v11.1.0.md) ||
A | [POLREF](https://github.com/ISISComputingGroup/ibex_developers_manual/wiki/POLREF-Instrument-Details)             || [10.0.0](https://github.com/ISISComputingGroup/IBEX/blob/master/release_notes/ReleaseNotes_v10.0.0.md) | Reflectometry Perspective unhidden in client [#6003 FMR kit OPI](https://github.com/ISISComputingGroup/IBEX/issues/6003) |
B | [RIKENFE](https://github.com/ISISComputingGroup/ibex_developers_manual/wiki/RIKEN-Front-End-Instrument-Details)           || [11.0.0](https://github.com/ISISComputingGroup/IBEX/blob/master/release_notes/ReleaseNotes_v11.0.0.md)  | Requires additional TPG300 and TRANSTECH IOCs |
B | [SANDALS](https://github.com/ISISComputingGroup/ibex_developers_manual/wiki/SANDALS-Instrument-Details)             |[7.1.0](https://github.com/ISISComputingGroup/IBEX/blob/master/release_notes/Release-Notes-v7.1.0.md) | [11.0.0](https://github.com/ISISComputingGroup/IBEX/blob/master/release_notes/ReleaseNotes_v11.0.0.md) | [#7324](https://github.com/ISISComputingGroup/IBEX/issues/7324) [#6861](https://github.com/ISISComputingGroup/IBEX/issues/6861) [#7198](https://github.com/ISISComputingGroup/IBEX/issues/7198) https://github.com/ISISComputingGroup/EPICS-ioc/pull/739 https://github.com/ISISComputingGroup/IBEX/issues/7546 https://github.com/ISISComputingGroup/IBEX/issues/7543 |
A |[SANS2D](https://github.com/ISISComputingGroup/ibex_developers_manual/wiki/SANS2D-Instrument-Details) || [10.0.0](https://github.com/ISISComputingGroup/IBEX/blob/master/release_notes/ReleaseNotes_v10.0.0.md) | [TCIOC scan rate fix](https://github.com/ISISComputingGroup/EPICS-ioc/pull/672)<br/> [axes.cmd fix](https://github.com/ISISComputingGroup/IBEX/issues/6997)<br/> [motionsetpoints tolerance fix](https://github.com/ISISComputingGroup/IBEX/issues/7045) <br/> [Correlation and lag data output fix](https://github.com/ISISComputingGroup/EPICS-LSICorrelator/pull/14) https://github.com/ISISComputingGroup/IBEX/issues/7166 <br/>[Fix motor moving for `HUBER` and `GALILMUL`](https://github.com/ISISComputingGroup/EPICS-motor/pull/52) |
B | SELAB | [7.4.0](https://github.com/ISISComputingGroup/IBEX/blob/master/release_notes/Release-Notes-v7.4.0.md) | [11.1.0](https://github.com/ISISComputingGroup/IBEX/blob/master/release_notes/ReleaseNotes_v11.1.0.md) | |
B | SOFTMAT | [7.4.0](https://github.com/ISISComputingGroup/IBEX/blob/master/release_notes/Release-Notes-v7.4.0.md) | [11.1.0](https://github.com/ISISComputingGroup/IBEX/blob/master/release_notes/ReleaseNotes_v11.1.0.md) |  |
B | [TOSCA](https://github.com/ISISComputingGroup/ibex_developers_manual/wiki/TOSCA-Instrument-Details)               | [10.0.0](https://github.com/ISISComputingGroup/IBEX/blob/master/release_notes/ReleaseNotes_v10.0.0.md) | [11.1.0](https://github.com/ISISComputingGroup/IBEX/blob/master/release_notes/ReleaseNotes_v11.1.0.md)  | |
B | [VESUVIO](https://github.com/ISISComputingGroup/ibex_developers_manual/wiki/VESUVIO-Instrument-Details)           | [7.1.0](https://github.com/ISISComputingGroup/IBEX/blob/master/release_notes/Release-Notes-v7.1.0.md) | [11.1.0](https://github.com/ISISComputingGroup/IBEX/blob/master/release_notes/ReleaseNotes_v11.1.0.md)  | |
A | [WISH](https://github.com/ISISComputingGroup/ibex_developers_manual/wiki/WISH-Instrument-Details) | SECI | [10.0.0](https://github.com/ISISComputingGroup/IBEX/blob/master/release_notes/ReleaseNotes_v10.0.0.md) |[#7019 rename ORC program in Galil code](https://github.com/ISISComputingGroup/IBEX/issues/7019)<br/> [#7025 WISH ORC fixes](https://github.com/ISISComputingGroup/IBEX/issues/7025)<br/> [#7083 Blockserver retry archiver upload](https://github.com/ISISComputingGroup/IBEX/issues/7083) [#7123 Jaws not moving wide open fix ](https://github.com/ISISComputingGroup/IBEX/issues/7123) [#6243 opi, support, ioc for HLX503 after hardware testing fixes](https://github.com/ISISComputingGroup/IBEX/issues/6243)  |
A | [ZOOM](https://github.com/ISISComputingGroup/ibex_developers_manual/wiki/ZOOM-Instrument-Details)                 | [7.4.0](https://github.com/ISISComputingGroup/IBEX/blob/master/release_notes/Release-Notes-v7.4.0.md)| [10.0.0](https://github.com/ISISComputingGroup/IBEX/blob/master/release_notes/ReleaseNotes_v10.0.0.md)  | |
B | DCLAB | | `master` (15/07/2022) | |
**TEST** |||
. | DEMO                     || [7.4.0](https://github.com/ISISComputingGroup/IBEX/blob/master/release_notes/Release-Notes-v7.4.0.md) | |
. | SCIDEMO                  || [8.0.0](https://github.com/ISISComputingGroup/IBEX/blob/master/release_notes/Release-Notes-v8.0.0.md) | |
. | NDXTEST1                 || [5.4.0](https://github.com/ISISComputingGroup/IBEX/blob/master/release_notes/Release-Notes-v5.4.0.md) | config not pushed to git |
. | NDXTEST2                 || Unknown | config not pushed to git |
**Part Running (Mini-inst)** |||
1 | [HIFI_CRYOMAG](https://github.com/ISISComputingGroup/ibex_developers_manual/wiki/HIFI_CRYOMAG-Instrument-Details) || *not currently running IBEX* but using EPICS for lvDCOM | None | | [OFFSPEC](OFFSPEC-Instrument-Details)            || [6.0.0](https://github.com/ISISComputingGroup/IBEX/blob/master/release_notes/Release-Notes-v6.0.0.md) (mini-inst) running ISISDAE, SECI2IBEX, JSCO4180_01. | [#4720](https://github.com/ISISComputingGroup/IBEX/issues/4720). When migrating check isisicp doesn't [take lots of memory](https://github.com/ISISComputingGroup/ibex_developers_manual/wiki/DAE-Trouble-Shooting#isisicpexe-keeps-allocating-4gb-of-memory-and-then-releasing-it) |
. | [SURF](https://github.com/ISISComputingGroup/ibex_developers_manual/wiki/SURF-Instrument-Details)            || [11.1.0](https://github.com/ISISComputingGroup/IBEX/blob/master/release_notes/ReleaseNotes_v11.1.0.md) |  |
. | [SXD](https://github.com/ISISComputingGroup/ibex_developers_manual/wiki/SXD-Instrument-Details) || [5.6.0](https://github.com/ISISComputingGroup/IBEX/blob/master/release_notes/Release-Notes-v5.6.0.md) (mini-inst) running ATTOCUBE. | When migrating check isisicp doesn't [take lots of memory](https://github.com/ISISComputingGroup/ibex_developers_manual/wiki/DAE-Trouble-Shooting#isisicpexe-keeps-allocating-4gb-of-memory-and-then-releasing-it) |
**Part Running (Just small parts)** |||
. | IMAT-UCB || [6.0.0](https://github.com/ISISComputingGroup/IBEX/blob/master/release_notes/Release-Notes-v6.0.0.md) running pixelman |  |  
**Not Running** |||
. | [CHIPIR](https://github.com/ISISComputingGroup/ibex_developers_manual/wiki/CHIPIR-Instrument-Details) || *not currently running IBEX* | Check isisicp doesn't [take lots of memory](https://github.com/ISISComputingGroup/ibex_developers_manual/wiki/DAE-Trouble-Shooting#isisicpexe-keeps-allocating-4gb-of-memory-and-then-releasing-it) |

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