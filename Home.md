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
1. [General Dates](General-Dates)

<a name="tocVision"></a>
## Project Vision ##
The objective of the IBEX/ICP project is to create a new control system for the neutron & muon instruments at ISIS.  The new control system will employ a modern, layered and distributed architecture, enabling the development of loosely-coupled client and server applications.  Device control and business logic will reside in the server applications.  The new control system, called IBEX, will be based on EPICS and related technologies.  In due course, IBEX will replace SECI, the current instrument control system used at ISIS.<br>
[Return to Contents](#tocContents)

<a name="tocFutureIdeas"></a>
## Future Ideas ##
The [[Future Ideas|Future-Ideas]] page collects ideas, suggestions and discussion points for things we might do in the future.  Please add your own ideas as well as your comments, observations & suggestions for ideas proposed by others.<br>
[Return to Contents](#tocContents)

<a name="tocMigrationPlan"></a>
## Instrument Migration Plan ##
The [[Instrument Migration Plan|Instrument-Migration-Plan]] page describes the current plan for migrating instruments from SECI to IBEX.<br>
[Return to Contents](#tocContents)

<a name="tocNetworkSummary"></a>
## Instrument Network Summary
The [[Instrument Network Summary|Instrument-Network Summary]] page summarises information about the network on each instrument (e.g. is the network private).<br>
[Return to Contents](#tocContents)

<a name="tocInstrumentInfo"></a>
## Instrument Information / Hotfixes
IBEX is all about controlling instruments.  In this section we document information about individual instruments.  IBEX is expected to provide support for the instrument described below.

[Release Group](Release-Group) | Instrument Details | Currently Running  | Notes / hotfixes
----- | ------------------ | ---------------------------------------------- | -------------
A | [ALF](ALF-Instrument-Details)                   | [7.1.0](https://github.com/ISISComputingGroup/IBEX/blob/master/release_notes/Release-Notes-v7.1.0.md) | [#5924](https://github.com/ISISComputingGroup/IBEX/issues/5924) [#6396](https://github.com/ISISComputingGroup/IBEX/issues/6396) |
A | [CRISP](Crisp-Instrument-Details)             | [7.4.0](https://github.com/ISISComputingGroup/IBEX/blob/master/release_notes/Release-Notes-v7.4.0.md) | Reflectometry Perspective unhidden in client<br/> [#6394](https://github.com/ISISComputingGroup/IBEX/issues/6394) |
. | [DETMON](DETMON-Instrument-Details)             | [7.4.0](https://github.com/ISISComputingGroup/IBEX/blob/master/release_notes/Release-Notes-v7.4.0.md) | IBEX is installed, need to complete [#4178](https://github.com/ISISComputingGroup/IBEX/issues/4178) <br/> [#4393](https://github.com/ISISComputingGroup/IBEX/issues/4393) <br/> [#4182](https://github.com/ISISComputingGroup/IBEX/issues/4182) |
A | [EMMA](EMMA-Instrument-Details)                 | [7.4.0](https://github.com/ISISComputingGroup/IBEX/blob/master/release_notes/Release-Notes-v7.4.0.md) | |
A | [EMU](EMU-Instrument-Details) | [7.4.0](https://github.com/ISISComputingGroup/IBEX/blob/master/release_notes/Release-Notes-v7.4.0.md) | [#5756 fix eurotherm comms](https://github.com/ISISComputingGroup/IBEX/issues/5756) <br/> [#6286 mercury itc fixes](https://github.com/ISISComputingGroup/IBEX/issues/6286) |
A | [ENGINX](ENGIN-X-Instrument-Details)            | [7.1.0](https://github.com/ISISComputingGroup/IBEX/blob/master/release_notes/Release-Notes-v7.1.0.md) | [#6396](https://github.com/ISISComputingGroup/IBEX/issues/6396) |
A | [ENGINX_SETUP](ENGIN-X-Instrument-Details)      | [7.1.0](https://github.com/ISISComputingGroup/IBEX/blob/master/release_notes/Release-Notes-v7.1.0.md) | |
A | [GEM](GEM-Instrument-Details)                   | [7.1.0](https://github.com/ISISComputingGroup/IBEX/blob/master/release_notes/Release-Notes-v7.0.0.md) | [#5497](https://github.com/ISISComputingGroup/IBEX/issues/5497) [#5342](https://github.com/ISISComputingGroup/IBEX/issues/5342) |
A | [HRPD](HRPD-Instrument-Details)                 | [7.1.0](https://github.com/ISISComputingGroup/IBEX/blob/master/release_notes/Release-Notes-v7.1.0.md) | [#5342](https://github.com/ISISComputingGroup/IBEX/issues/5342) [#6396](https://github.com/ISISComputingGroup/IBEX/issues/6396) |
A | HRPD_SETUP                 | [7.1.0](https://github.com/ISISComputingGroup/IBEX/blob/master/release_notes/Release-Notes-v7.1.0.md) | [#5342](https://github.com/ISISComputingGroup/IBEX/issues/5342) |
A | [IMAT](IMAT-Instrument-Details)                 | [7.4.0](https://github.com/ISISComputingGroup/IBEX/blob/master/release_notes/Release-Notes-v7.4.0.md) | [in position fix](https://github.com/ISISComputingGroup/EPICS-motionSetPoints/pull/20)<br/>[6423](https://github.com/ISISComputingGroup/IBEX/issues/6423)<br/>[ILM200 Protocol Fix](https://github.com/ISISComputingGroup/IBEX/issues/6328) |
A | [INES](Ines-Instrument-Details)               | [7.1.0](https://github.com/ISISComputingGroup/IBEX/blob/master/release_notes/Release-Notes-v7.1.0.md) | |
. | [INTER](INTER-Instrument-Details)             | [7.4.0](https://github.com/ISISComputingGroup/IBEX/blob/master/release_notes/Release-Notes-v7.4.0.md) | Reflectometry Perspective unhidden in client<br/>[#6394](https://github.com/ISISComputingGroup/IBEX/issues/6394)<br/>[6423](https://github.com/ISISComputingGroup/IBEX/issues/6423) |
A | [IRIS](IRIS-Instrument-Details)                 | [7.4.0](https://github.com/ISISComputingGroup/IBEX/blob/master/release_notes/Release-Notes-v7.4.0.md) | [#6286](https://github.com/ISISComputingGroup/IBEX/issues/6286)<br/>[in position fix](https://github.com/ISISComputingGroup/EPICS-motionSetPoints/pull/20)<br/>[6423](https://github.com/ISISComputingGroup/IBEX/issues/6423) | 
A | IRIS_SETUP | [7.1.0](https://github.com/ISISComputingGroup/IBEX/blob/master/release_notes/Release-Notes-v7.1.0.md) | |
A | [LARMOR](LARMOR-Instrument-Details)             | [7.4.0](https://github.com/ISISComputingGroup/IBEX/blob/master/release_notes/Release-Notes-v7.4.0.md) | [in position fix](https://github.com/ISISComputingGroup/EPICS-motionSetPoints/pull/20)<br/>[6392](https://github.com/ISISComputingGroup/IBEX/issues/6392)<br/>[6409](https://github.com/ISISComputingGroup/IBEX/issues/6409)<br/>[6414](https://github.com/ISISComputingGroup/IBEX/issues/6414)<br/>[6423](https://github.com/ISISComputingGroup/IBEX/issues/6423)<br/>[CAEN channel names fix](https://github.com/ISISComputingGroup/IBEX/issues/6403)<br/>[#6286](https://github.com/ISISComputingGroup/IBEX/issues/6286)|
A | [NIMROD](NIMROD-Instrument-Details)|
A | [LET](LET-Instrument-Details) | [7.4.0](https://github.com/ISISComputingGroup/IBEX/blob/master/release_notes/Release-Notes-v7.4.0.md) | [mclennan homing issue hotfix](https://github.com/ISISComputingGroup/EPICS-motor/commit/e7b4701bb79b7ba8aef21e1a2b57f02ef1046f79)<br/>[#6286](https://github.com/ISISComputingGroup/IBEX/issues/6286)|
A | [LOQ](LOQ-Instrument-Details)                   | [7.4.0](https://github.com/ISISComputingGroup/IBEX/blob/master/release_notes/Release-Notes-v7.4.0.md) | [in position fix](https://github.com/ISISComputingGroup/EPICS-motionSetPoints/pull/20)<br/>[6392](https://github.com/ISISComputingGroup/IBEX/issues/6392)<br/>[6409](https://github.com/ISISComputingGroup/IBEX/issues/6409)<br/>[6414](https://github.com/ISISComputingGroup/IBEX/issues/6414)<br/>[6423](https://github.com/ISISComputingGroup/IBEX/issues/6423)|
A | [MAPS](MAPS-Instrument-Details)             | [7.1.0](https://github.com/ISISComputingGroup/IBEX/blob/master/release_notes/Release-Notes-v7.1.0.md) | [#5497](https://github.com/ISISComputingGroup/IBEX/issues/5497) |
A | [MARI](MARI-Instrument-Details)               | [7.1.0](https://github.com/ISISComputingGroup/IBEX/blob/master/release_notes/Release-Notes-v7.1.0.md) | |
A | [MERLIN](MERLIN-Instrument-Details)             | [7.1.0](https://github.com/ISISComputingGroup/IBEX/blob/master/release_notes/Release-Notes-v7.1.0.md) | [#5497](https://github.com/ISISComputingGroup/IBEX/issues/5497) |
A | [MUONFE](MUON-Front-End-Instrument-Details)     | [7.1.0](https://github.com/ISISComputingGroup/IBEX/blob/master/release_notes/Release-Notes-v7.1.0.md) | |
A |[MUSR](MUSR-Instrument-Details) | [7.4.1](https://github.com/ISISComputingGroup/IBEX/blob/master/release_notes/Release-Notes-v7.4.1.md) | HOTFIX - changed (generated) `zfcntrl.db` to autosave `autofeedback` mode. Autosave and limits on setpoints, configurable stability tolerance on [thurlby](https://github.com/ISISComputingGroup/IBEX/issues/6397)<br/>[CAEN channel names fix](https://github.com/ISISComputingGroup/IBEX/issues/6403) |
A | [NIMROD](NIMROD-Instrument-Details) | [7.4.0](https://github.com/ISISComputingGroup/IBEX/blob/master/release_notes/Release-Notes-v7.4.0.md) | |
A | [OSIRIS](Osiris-Instrument-Details)           | [7.4.0](https://github.com/ISISComputingGroup/IBEX/blob/master/release_notes/Release-Notes-v7.4.0.md) | [#6286](https://github.com/ISISComputingGroup/IBEX/issues/6286)<br/>[in position fix](https://github.com/ISISComputingGroup/EPICS-motionSetPoints/pull/20)<br/>[6423](https://github.com/ISISComputingGroup/IBEX/issues/6423)<br/>[6423](https://github.com/ISISComputingGroup/IBEX/issues/6423) |
A | [POLARIS](POLARIS-Instrument-Details)           | [7.1.0](https://github.com/ISISComputingGroup/IBEX/blob/master/release_notes/Release-Notes-v7.1.0.md) | [#5342](https://github.com/ISISComputingGroup/IBEX/issues/5342) |
. | [POLREF](POLREF-Instrument-Details)             | [7.4.0](https://github.com/ISISComputingGroup/IBEX/blob/master/release_notes/Release-Notes-v7.4.0.md) | Reflectometry Perspective unhidden in client<br/>[#6394](https://github.com/ISISComputingGroup/IBEX/issues/6394)<br/>[6423](https://github.com/ISISComputingGroup/IBEX/issues/6423)<br/>[#6422](https://github.com/ISISComputingGroup/IBEX/issues/6422)<br/>Also increase NELEMENTS from 100000 to 4000000 in DAE liveview.cmd|
A | [RIKENFE](RIKEN-Front-End-Instrument-Details)           | [7.1.0](https://github.com/ISISComputingGroup/IBEX/blob/master/release_notes/Release-Notes-v7.1.0.md)  | |
A | [SANDALS](SANDALS-Instrument-Details)             | [7.1.0](https://github.com/ISISComputingGroup/IBEX/blob/master/release_notes/Release-Notes-v7.1.0.md) | [#5497](https://github.com/ISISComputingGroup/IBEX/issues/5497) |
A | SELAB | [7.4.0](https://github.com/ISISComputingGroup/IBEX/blob/master/release_notes/Release-Notes-v7.4.0.md) | |
A | SOFTMAT | [7.4.0](https://github.com/ISISComputingGroup/IBEX/blob/master/release_notes/Release-Notes-v7.4.0.md) | |
A | [TOSCA](TOSCA-Instrument-Details)               | [7.1.0](https://github.com/ISISComputingGroup/IBEX/blob/master/release_notes/Release-Notes-v7.1.0.md) | |
A | [VESUVIO](VESUVIO-Instrument-Details)           | [7.1.0](https://github.com/ISISComputingGroup/IBEX/blob/master/release_notes/Release-Notes-v7.1.0.md)  | |
A | [ZOOM](ZOOM-Instrument-Details)                 | [7.4.0](https://github.com/ISISComputingGroup/IBEX/blob/master/release_notes/Release-Notes-v7.4.0.md) | [in position fix](https://github.com/ISISComputingGroup/EPICS-motionSetPoints/pull/20)<br/>[6423](https://github.com/ISISComputingGroup/IBEX/issues/6423)<br/>[6392](https://github.com/ISISComputingGroup/IBEX/issues/6392)<br/>[6409](https://github.com/ISISComputingGroup/IBEX/issues/6409)<br/>[6414](https://github.com/ISISComputingGroup/IBEX/issues/6414)<br/>[CAEN channel names fix](https://github.com/ISISComputingGroup/IBEX/issues/6403)<br/>[#6286](https://github.com/ISISComputingGroup/IBEX/issues/6286)|
A | [NIMROD](NIMROD-Instrument-Details) |
**TEST** |||
. | DEMO                     | [7.4.0](https://github.com/ISISComputingGroup/IBEX/blob/master/release_notes/Release-Notes-v7.4.0.md) | |
. | SCIDEMO                  | [7.4.0](https://github.com/ISISComputingGroup/IBEX/blob/master/release_notes/Release-Notes-v7.4.0.md) | |
. | NDXTEST1                 | [5.4.0](https://github.com/ISISComputingGroup/IBEX/blob/master/release_notes/Release-Notes-v5.4.0.md) | config not pushed to git |
. | NDXTEST2                 | Unknown | config not pushed to git |
**Part Running (Mini-inst)** |||
1 | [HIFI_CRYOMAG](HIFI_CRYOMAG-Instrument-Details) | *not currently running IBEX* but using EPICS for lvDCOM | None |
1 |[SANS2D](SANS2D-Instrument-Details) | *running mini-inst not currently running IBEX* but using EPICS for the CAEN IOC using release [7.2.1](https://github.com/ISISComputingGroup/IBEX/blob/master/release_notes/Release-Notes-v7.2.1.md). | https://github.com/ISISComputingGroup/EPICS-galil/pull/43/. When migrating check isisicp doesn't [take lots of memory](https://github.com/ISISComputingGroup/ibex_developers_manual/wiki/DAE-Trouble-Shooting#isisicpexe-keeps-allocating-4gb-of-memory-and-then-releasing-it)
. | [OFFSPEC](OFFSPEC-Instrument-Details)            | [6.0.0](https://github.com/ISISComputingGroup/IBEX/blob/master/release_notes/Release-Notes-v6.0.0.md) (mini-inst) running ISISDAE, SECI2IBEX, JSCO4180_01. | [#4720](https://github.com/ISISComputingGroup/IBEX/issues/4720). When migrating check isisicp doesn't [take lots of memory](https://github.com/ISISComputingGroup/ibex_developers_manual/wiki/DAE-Trouble-Shooting#isisicpexe-keeps-allocating-4gb-of-memory-and-then-releasing-it) |
. | [SURF](SURF-Instrument-Details)            | [7.4.0](https://github.com/ISISComputingGroup/IBEX/blob/master/release_notes/Release-Notes-v7.4.0.md) | Reflectometry Perspective unhidden in client<br/>[#6394](https://github.com/ISISComputingGroup/IBEX/issues/6394)<br/>[6423](https://github.com/ISISComputingGroup/IBEX/issues/6423) |
. | [SXD](SXD-Instrument-Details) | [5.6.0](https://github.com/ISISComputingGroup/IBEX/blob/master/release_notes/Release-Notes-v5.6.0.md) (mini-inst) running ATTOCUBE. | When migrating check isisicp doesn't [take lots of memory](https://github.com/ISISComputingGroup/ibex_developers_manual/wiki/DAE-Trouble-Shooting#isisicpexe-keeps-allocating-4gb-of-memory-and-then-releasing-it) |
**Part Running (Just small parts)** |||
. | IMAT-UCB | [6.0.0](https://github.com/ISISComputingGroup/IBEX/blob/master/release_notes/Release-Notes-v6.0.0) running pixelman |  |  
**Not Running** |||
. | [CHIPIR](CHIPIR-Instrument-Details)             | *not currently running IBEX* | Check isisicp doesn't [take lots of memory](https://github.com/ISISComputingGroup/ibex_developers_manual/wiki/DAE-Trouble-Shooting#isisicpexe-keeps-allocating-4gb-of-memory-and-then-releasing-it) |
. | WISH                        | *not currently running IBEX* | Check isisicp doesn't [take lots of memory](https://github.com/ISISComputingGroup/ibex_developers_manual/wiki/DAE-Trouble-Shooting#isisicpexe-keeps-allocating-4gb-of-memory-and-then-releasing-it) |

[Return to Contents](#tocContents)

<a name="tocReleases"></a>
## Releases ##

| Version | Date (Created)       |IBEX Server | IBEX GUI  | Genie Python |Release Notes | 
| ------- | ----------           | -----      | ------------  | -------- | -------- |
| V7.4.1  | 12-04-2021 | [v7.4.1](https://github.com/ISISComputingGroup/EPICS/tree/Release_7.4.1) | [v7.4.1](https://github.com/ISISComputingGroup/ibex_gui/tree/Release_7.4.1) | [v7.4.1](https://github.com/ISISComputingGroup/genie_python/tree/Release_7.4.1) | [Release Notes v7.4.1](https://github.com/ISISComputingGroup/IBEX/blob/master/release_notes/Release-Notes-v7.4.1.md)
| V7.4.0  | 05-04-2021 | [v7.4.0](https://github.com/ISISComputingGroup/EPICS/tree/Release_7.4.0) | [v7.4.0](https://github.com/ISISComputingGroup/ibex_gui/tree/Release_7.4.0) | [v7.4.0](https://github.com/ISISComputingGroup/genie_python/tree/Release_7.4.0) | [Release Notes v7.4.0](https://github.com/ISISComputingGroup/IBEX/blob/master/release_notes/Release-Notes-v7.4.0.md)
| V7.3.0  | 26-01-2021 | [v7.3.0](https://github.com/ISISComputingGroup/EPICS/tree/Release_7.3.0) | [v7.3.0](https://github.com/ISISComputingGroup/ibex_gui/tree/Release_7.3.0) | [v7.3.0](https://github.com/ISISComputingGroup/genie_python/tree/Release_7.3.0) | [Release Notes v7.3.0](https://github.com/ISISComputingGroup/IBEX/blob/master/release_notes/Release-Notes-v7.3.0.md) |
| V7.2.1  | 14-09-2020 | [v7.2.1](https://github.com/ISISComputingGroup/EPICS/tree/Release_7.2.1) | [v7.2.1](https://github.com/ISISComputingGroup/ibex_gui/tree/Release_7.2.1) | [v7.2.1](https://github.com/ISISComputingGroup/genie_python/tree/Release_7.2.1) | [Release Notes v7.2.1](https://github.com/ISISComputingGroup/IBEX/blob/master/release_notes/Release-Notes-v7.2.1.md) |
| V7.2.0  | 12-08-2020 | [v7.2.0](https://github.com/ISISComputingGroup/EPICS/tree/Release_7.2.0) | [v7.2.0](https://github.com/ISISComputingGroup/ibex_gui/tree/Release_7.2.0) | [v7.2.0](https://github.com/ISISComputingGroup/genie_python/tree/Release_7.2.0) | [Release Notes v7.2.0](https://github.com/ISISComputingGroup/IBEX/blob/master/release_notes/Release-Notes-v7.2.0.md) |
| V7.1.0  | 18-07-2020 | [v7.1.0](https://github.com/ISISComputingGroup/EPICS/tree/Release_7.1.0) | [v7.1.0](https://github.com/ISISComputingGroup/ibex_gui/tree/Release_7.1.0) | [v7.1.0](https://github.com/ISISComputingGroup/genie_python/tree/Release_7.1.0) | [Release Notes v7.1.0](https://github.com/ISISComputingGroup/IBEX/blob/master/release_notes/Release-Notes-v7.1.0.md) |
| V7.0.0  | 11-06-2020 | [v7.0.0](https://github.com/ISISComputingGroup/EPICS/tree/Release_7.0.0) | [v7.0.0](https://github.com/ISISComputingGroup/ibex_gui/tree/Release_7.0.0) | [v7.0.0](https://github.com/ISISComputingGroup/genie_python/tree/Release_7.0.0) | [Release Notes v7.0.0](https://github.com/ISISComputingGroup/IBEX/blob/master/release_notes/Release-Notes-v7.0.0.md) |
| V6.0.2  | 14-02-2020 | - | [v6.0.2](https://github.com/ISISComputingGroup/ibex_gui/tree/Release_6.0.2) | - | [Release Notes v6.0.2](https://github.com/ISISComputingGroup/IBEX/blob/master/release_notes/Release-Notes-v6.0.2.md) |
| V6.0.1  | 14-02-2020 | [v6.0.1](https://github.com/ISISComputingGroup/EPICS/tree/Release_6.0.1) | - | - | [Release Notes v6.0.1](https://github.com/ISISComputingGroup/IBEX/blob/master/release_notes/Release-Notes-v6.0.1.md) |
| V6.0.0  | 28-01-2020 | [v6.0.0](https://github.com/ISISComputingGroup/EPICS/tree/Release_6.0.0) | [v6.0.0](https://github.com/ISISComputingGroup/ibex_gui/tree/Release_6.0.0) | [v6.0.0](https://github.com/ISISComputingGroup/genie_python/tree/Release_6.0.0) | [Release Notes v6.0.0](https://github.com/ISISComputingGroup/IBEX/blob/master/release_notes/Release-Notes-v6.0.0.md) |
| V5.5.0  | 09-08-2019 | [v5.5.0](https://github.com/ISISComputingGroup/EPICS/tree/Release_5.5.0) | [v5.5.0](https://github.com/ISISComputingGroup/ibex_gui/tree/Release_5.5.0) | [v5.5.0](https://github.com/ISISComputingGroup/genie_python/tree/Release_5.5.0) | [Release Notes v5.5.0](https://github.com/ISISComputingGroup/IBEX/blob/master/release_notes/Release-Notes-v5.5.0.md) | 
| V5.4.0  | 10-05-2019 | [v5.4.0](https://github.com/ISISComputingGroup/EPICS/tree/v5.4.0) | [v5.4.0](https://github.com/ISISComputingGroup/ibex_gui/tree/v5.4.0) | [v5.4.0](https://github.com/ISISComputingGroup/genie_python/tree/v5.4.0) | [Release Notes v5.4.0](https://github.com/ISISComputingGroup/IBEX/blob/master/release_notes/Release-Notes-v5.4.0.md) | 
| V5.3.0  | 12-04-2019 | [v5.3.0](https://github.com/ISISComputingGroup/EPICS/tree/v5.3.0) | [v5.3.0](https://github.com/ISISComputingGroup/ibex_gui/tree/v5.3.0) | [v5.3.0](https://github.com/ISISComputingGroup/genie_python/tree/v5.3.0) | [Release Notes v5.3.0](https://github.com/ISISComputingGroup/IBEX/blob/master/release_notes/Release-Notes-v5.3.0.md) | 
| V5.2.0  | 29-01-2019 | [`c1518a2`](https://github.com/ISISComputingGroup/EPICS/tree/v5.2.0) | [`8edfc63`](https://github.com/ISISComputingGroup/ibex_gui/tree/Release_5.2.0) | [`5de4d52`](https://github.com/ISISComputingGroup/genie_python/tree/v5.2.0) | [Release Notes v5.2.0](https://github.com/ISISComputingGroup/IBEX/blob/master/release_notes/Release-Notes-v5.2.0.md) | 
| V5.1.0  | 28-08-2018 | [`9d5d2df`](https://github.com/ISISComputingGroup/EPICS/tree/v5.1.0) | [`836f10f`](https://github.com/ISISComputingGroup/ibex_gui/tree/v5.1.0) | [`f77ee7c`](https://github.com/ISISComputingGroup/genie_python/tree/v5.1.0) | [Release Notes v5.1.0](https://github.com/ISISComputingGroup/IBEX/blob/master/release_notes/Release-Notes-v5.1.0.md) | 
| V5.0.1  | 28-08-2018 | [`610750`](https://github.com/ISISComputingGroup/EPICS/tree/v5.0.1) | [`eb658f1`](https://github.com/ISISComputingGroup/ibex_gui/tree/v5.0.1) | [`b08f89f`](https://github.com/ISISComputingGroup/genie_python/tree/v5.0.1) | [Release Notes v5.0.1](https://github.com/ISISComputingGroup/IBEX/blob/master/release_notes/Release-Notes-v5.0.1.md) | 
| V5.0.0  | 28-08-2018 | [`094c313`](https://github.com/ISISComputingGroup/EPICS/tree/Release_5.0.0) | [`fe575fb`](https://github.com/ISISComputingGroup/ibex_gui/tree/Release_5.0.0) | [`b53a70e`](https://github.com/ISISComputingGroup/genie_python/tree/Release_5.0.0) | [Release Notes v5.0.0](https://github.com/ISISComputingGroup/IBEX/blob/master/release_notes/Release-Notes-v5.0.0.md) | 
| V4.4.3  | 26-06-2018 | - | [`91e9b0f`](https://github.com/ISISComputingGroup/ibex_gui/tree/v4.4.3) | - | [Release Notes v4.4.3](https://github.com/ISISComputingGroup/IBEX/blob/master/release_notes/Release-Notes-v4.4.3.md) | 
| V4.4.1  | 31-04-2018 | [`18ebf73`](https://github.com/ISISComputingGroup/EPICS/tree/v4.4.1) | [`a96b01a`](https://github.com/ISISComputingGroup/ibex_gui/tree/v4.4.1) | [`7fac7c5`](https://github.com/ISISComputingGroup/genie_python/tree/v4.4.1) | [Release Notes v4.4.1](https://github.com/ISISComputingGroup/IBEX/blob/master/release_notes/Release-Notes-v4.4.1.md) | 
| V4.4.0  | 27-04-2018 | [`b628d67`](https://github.com/ISISComputingGroup/EPICS/tree/v4.4.0) | [`546960a`](https://github.com/ISISComputingGroup/ibex_gui/tree/v4.4.0) | [`730d531`](https://github.com/ISISComputingGroup/genie_python/tree/v4.4.0) | [Release Notes v4.4.0](https://github.com/ISISComputingGroup/IBEX/blob/master/release_notes/Release-Notes-v4.4.0.md) | 
| V4.3.2  | 27-04-2018 | - | [`4BFF25C`](https://github.com/ISISComputingGroup/ibex_gui/tree/v4.3.2) | - | [Release Notes v4.3.2](https://github.com/ISISComputingGroup/IBEX/blob/master/release_notes/Release-Notes-v4.3.2.md) | 
| V4.3.1  | 26-03-2018 | [`271e4cc`](https://github.com/ISISComputingGroup/EPICS/tree/v4.3.1) | [`70e68d9`](https://github.com/ISISComputingGroup/ibex_gui/tree/v4.3.1) | [`04BF0A4`](https://github.com/ISISComputingGroup/genie_python/tree/v4.3.1)   | [Release Notes v4.3.1](https://github.com/ISISComputingGroup/IBEX/blob/master/release_notes/Release-Notes-v4.3.1.md) | 
| V4.3.0  | 22-02-2018 | [`34df0d0`](https://github.com/ISISComputingGroup/EPICS/tree/v4.3.0) | [`8b0cd78`](https://github.com/ISISComputingGroup/ibex_gui/tree/v4.3.0) | [`cdf18bc`](https://github.com/ISISComputingGroup/genie_python/tree/v4.3.0)   | [Release Notes v4.3.0](https://github.com/ISISComputingGroup/IBEX/blob/master/release_notes/Release-Notes-v4.3.0.md) | 
| V4.2.0  | 24-01-2018 | [`761d297c`](https://github.com/ISISComputingGroup/EPICS/tree/v4.2.0) | [`5d54efbf`](https://github.com/ISISComputingGroup/ibex_gui/tree/v4.2.0) | [`170d4a4a`](https://github.com/ISISComputingGroup/genie_python/tree/v4.2.0)   | [Release Notes v4.2.0](https://github.com/ISISComputingGroup/IBEX/blob/master/release_notes/Release-Notes-v4.2.0.md) | 
| V4.2.0 RC  | 24-01-2018 | [`2b8747c`](https://github.com/ISISComputingGroup/EPICS/tree/v4.2.0_RC) | [`7589f76`](https://github.com/ISISComputingGroup/ibex_gui/tree/v4.2.0RC) | [`170d4a4a`](https://github.com/ISISComputingGroup/genie_python/tree/v4.2.0)   | [Release Notes v4.2.0](https://github.com/ISISComputingGroup/IBEX/blob/master/release_notes/Release-Notes-v4.2.0.md) | 
| V4.1.0 RC1 | 10-10-2017 | [`f9f7726`](https://github.com/ISISComputingGroup/EPICS/tree/V4.1.0) | [`7d85726`](https://github.com/ISISComputingGroup/ibex_gui/tree/V4.1.0) | [`99c005f`](https://github.com/ISISComputingGroup/genie_python/tree/V4.1.0)  | [Release Notes v4.1.0](https://github.com/ISISComputingGroup/IBEX/blob/master/release_notes/Release-Notes-v4.1.0.md) | 
| V4.0.1 RC1 | 17-09-2017 | [`00401a0`](https://github.com/ISISComputingGroup/EPICS/tree/00401a0) | - | -  | [Release Notes v4.0.0](https://github.com/ISISComputingGroup/IBEX/blob/master/release_notes/Release-Notes-v4.0.0.md) | 
| V4.0.0 | 11-09-2017 | [`207ce46`](https://github.com/ISISComputingGroup/EPICS/tree/v4.0.0_RC2) | [`ed4d74c`](https://github.com/ISISComputingGroup/ibex_gui/tree/v4.0.0) | [`4e0d850`](https://github.com/ISISComputingGroup/genie_python/tree/v4.0.0)  | [Release Notes v4.0.0](https://github.com/ISISComputingGroup/IBEX/blob/master/release_notes/Release-Notes-v4.0.0.md) | 
| V4.0.0 RC1 | 05-09-2017 | [`d2e970a`](https://github.com/ISISComputingGroup/EPICS/tree/v4.0.0) | - | [`d46eba6`](https://github.com/ISISComputingGroup/genie_python/tree/v4.0.0)  | [Release Notes v4.0.0](https://github.com/ISISComputingGroup/IBEX/blob/master/release_notes/Release-Notes-v4.0.0.md) | 
| V3.2.1 | 02-04-2017 | - | [`7ef2b4c`](https://github.com/ISISComputingGroup/ibex_gui/tree/Release_3.2.1) | - | [Release Notes v3.2.1](https://github.com/ISISComputingGroup/IBEX/blob/master/release_notes/Release-Notes-v3.2.1.md) | 
| V3.2.0 | 03-03-2017 | [`b4f8482`](https://github.com/ISISComputingGroup/EPICS/tree/v3.2.0) | [`5abc44b`](https://github.com/ISISComputingGroup/ibex_gui/tree/v3.2.0) | [`9b0c0ad`](https://github.com/ISISComputingGroup/genie_python/tree/v3.2.0)  | [Release Notes v3.2.0](https://github.com/ISISComputingGroup/IBEX/blob/master/release_notes/Release-Notes-v3.2.0.md) | 
| V3.2.0 RC1 | 18-04-2017 | [`61a7cfc`](https://github.com/ISISComputingGroup/EPICS/commit/d201d4ddcaccd637509765567b661eb1af781880) | [`d201d4d`](https://github.com/ISISComputingGroup/ibex_gui/commit/5abc44b7ef85c557cd47c54b1e450b3635c908d6) | [`2764829`](https://github.com/ISISComputingGroup/genie_python/commit/27648294b709f974830412655c24bfb4af2347e6)  | [Release Notes v3.2.0](https://github.com/ISISComputingGroup/IBEX/blob/master/release_notes/Release-Notes-v3.2.0.md) | 
| V3.1.1 | 03-03-2017 | [46dd4e](https://github.com/ISISComputingGroup/EPICS/tree/v3.1.0) | [`42e560d`](https://github.com/ISISComputingGroup/ibex_gui/tree/Release_3.1.1) | [`b5fd12`](https://github.com/ISISComputingGroup/genie_python/tree/v3.1.0)  | [Release Notes v3.1.1](https://github.com/ISISComputingGroup/IBEX/blob/master/release_notes/Release-Notes-v3.1.1.md) | 
| V3.1.0 | 03-02-2017 | [46dd4e](https://github.com/ISISComputingGroup/EPICS/tree/v3.1.0) | [`2b2363`](https://github.com/ISISComputingGroup/ibex_gui/tree/v3.1.0) | [`b5fd12`](https://github.com/ISISComputingGroup/genie_python/tree/v3.1.0)  | [Release Notes v3.1.0](https://github.com/ISISComputingGroup/IBEX/blob/master/release_notes/Release-Notes-v3.1.0.md) | 
| V3.1.0 RC2 | 03-02-2017 |[`c3b67ca`](https://github.com/ISISComputingGroup/EPICS/tree/c3b67cacbe920f0b2a2a010331c69a2e0f8e67d0) | [`f6a00c6`](https://github.com/ISISComputingGroup/ibex_gui/tree/f6a00c62ba676e371f4565df513fc95113c7363c) | [`3ec505`](https://github.com/ISISComputingGroup/genie_python/tree/3ec505fc758309620c33cdc88af6abe55233b7a0)  | [Release Notes v3.1.0](https://github.com/ISISComputingGroup/IBEX/blob/master/release_notes/Release-Notes-v3.1.0.md) | 
| V3.1.0 RC | 01-02-2017 |[`0b0d70f`](https://github.com/ISISComputingGroup/EPICS/tree/b84a6f4ca4c36b0e95c7ee4beb947e7c4077da98) | [`f6a00c6`](https://github.com/ISISComputingGroup/ibex_gui/tree/f6a00c62ba676e371f4565df513fc95113c7363c) | [`3ec505`](https://github.com/ISISComputingGroup/genie_python/tree/3ec505fc758309620c33cdc88af6abe55233b7a0)  | [Release Notes v3.1.0](https://github.com/ISISComputingGroup/IBEX/blob/master/release_notes/Release-Notes-v3.1.0.md) | 
| V3.0.0  | 01-16-2017 |[`0e80dca`](https://github.com/ISISComputingGroup/EPICS/tree/0e80dcace185952b746eb9fae8ccb418eb4329a4) | [`dda8e2`](https://github.com/ISISComputingGroup/ibex_gui/tree/dda8e2b20ab94f429b162d5374a4efa11eb3abd2) | [`cea64c`](https://github.com/ISISComputingGroup/genie_python/tree/cea64c85ba23382e91e8e325d9e919ef71deaf5d)  | [Release Notes v3.0.0](https://github.com/ISISComputingGroup/IBEX/blob/master/release_notes/Release-Notes-v3.0.0.md) | 
| V2.2.0  | 04-11-2016 |[`57a230 (BUILD 23)`](https://github.com/ISISComputingGroup/EPICS/tree/57a2309a91dd320b5244da3721eb967f56e8b668) | [`55a457 (Build 38)`](https://github.com/ISISComputingGroup/ibex_gui/tree/55a457e37fcaacdf6a7dc7a66c6140bc985929d4) | [`cea64c (BUILD 45)`](https://github.com/ISISComputingGroup/genie_python/tree/cea64c85ba23382e91e8e325d9e919ef71deaf5d)  | [Release Notes v2.2.0](https://github.com/ISISComputingGroup/IBEX/blob/master/release_notes/Release-Notes-v2.2.0.md) | 
| V2.1.0.IRIS  | 26-09-2016 | - | [`916433 (Build local)`](https://github.com/ISISComputingGroup/ibex_gui/releases/tag/v2.1.0.IRIS) | - | [ReleaseNotes V2.1.0.IRIS](https://github.com/ISISComputingGroup/IBEX/blob/master/release_notes/ReleaseNotes_V2.1.0.IRIS.md) | 
| V2.1.0  | 08-09-2016 | [`d2ec6b (BUILD 1251)`](https://github.com/ISISComputingGroup/EPICS/tree/d2ec6b5891c681676a8705dbe793c6433f8eeeb1) | [`14af23 (Build 562)`](https://github.com/ISISComputingGroup/ibex_gui/tree/14af23ee7d895e17ad16a3888cab2cb0dd697072) | [`4591719 (BUILD 213)`](https://github.com/ISISComputingGroup/genie_python/tree/4591719)  | [ReleaseNotes V2.1.0](https://github.com/ISISComputingGroup/IBEX/blob/master/release_notes/ReleaseNotes_v2.1.0.md) | 
| V2.0.0  | 27-06-2016 | [`f5ca968 (BUILD 1179)`](https://github.com/ISISComputingGroup/EPICS/tree/f5ca968) | [`2a93a48 (BUILD 482)`](https://github.com/ISISComputingGroup/ibex_gui/tree/2a93a48919841d077b907b62aa6cdc0e6fcff24a) | [`fa85872 (BUILD 194)`](https://github.com/ISISComputingGroup/genie_python/tree/fa858726f9b7b1d24b11da196bf7a666195e5b3a ) | [ReleaseNotes V2.0.0](https://github.com/ISISComputingGroup/IBEX/blob/master/release_notes/ReleaseNotes_v2.0.0.md) | 
| V1.0.0  |  | *anything before 2.0.0* | | | | 
| [`2d6c5ca`](https://github.com/ISISComputingGroup/EPICS/tree/2d6c5ca)  | 01/06/2016  | BUILD 1151 | | |   |
| V0.0.0 | Upcoming | | | | [Release Notes Upcoming](https://github.com/ISISComputingGroup/IBEX/blob/master/release_notes/ReleaseNotes_Upcoming.md) |


[Return to Contents](#tocContents)

<a name="tocSprintDemos"></a>

## Installed Software

[currently IBEX specific installed software](installed-software)

<a name="tocSpecificDevices"></a>
## Information about Specific Instrument Devices ##
In this section we document information about specific devices attached to individual instruments.

1. [Two Tier Sample Changer](https://github.com/ISISComputingGroup/IBEX/wiki/TwoTierSampleChanger)
1. [Motion Control: Set Points & Limits](https://github.com/ISISComputingGroup/IBEX/wiki/Motion-Control)
1. [ALF Goniometer Axes](https://github.com/ISISComputingGroup/IBEX/wiki/ALF-Goniometer-Axes)

[Return to Contents](#tocContents)