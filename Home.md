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
A | [CRISP](Crisp-Instrument-Details)             | [7.2.0](https://github.com/ISISComputingGroup/IBEX/blob/master/release_notes/Release-Notes-v7.2.0.md) | Reflectometry Perspective unhidden in client<br/> [#6394](https://github.com/ISISComputingGroup/IBEX/issues/6394) |
. | [DETMON](DETMON-Instrument-Details)             | [7.4.0](https://github.com/ISISComputingGroup/IBEX/blob/master/release_notes/Release-Notes-v7.4.0.md) | IBEX is installed, need to complete [#4178](https://github.com/ISISComputingGroup/IBEX/issues/4178) <br/> [#4393](https://github.com/ISISComputingGroup/IBEX/issues/4393) <br/> [#4182](https://github.com/ISISComputingGroup/IBEX/issues/4182)<br/>[#6394](https://github.com/ISISComputingGroup/IBEX/issues/6394)|
A | [EMMA](EMMA-Instrument-Details)                 | [7.4.0](https://github.com/ISISComputingGroup/IBEX/blob/master/release_notes/Release-Notes-v7.4.0.md) | [#6394](https://github.com/ISISComputingGroup/IBEX/issues/6394) |
A | [EMU](EMU-Instrument-Details) | [7.4.0](https://github.com/ISISComputingGroup/IBEX/blob/master/release_notes/Release-Notes-v7.4.0.md) | [#5756 fix eurotherm comms](https://github.com/ISISComputingGroup/IBEX/issues/5756) <br/> [#6286 mercury itc fixes](https://github.com/ISISComputingGroup/IBEX/issues/6286)<br/>[#6394](https://github.com/ISISComputingGroup/IBEX/issues/6394)<br/>[TRITON Channel poll rate fix](https://github.com/ISISComputingGroup/IBEX/issues/6484)<br/> Stream Device with `maxRetries` for mercury testing|
A | [ENGINX](ENGIN-X-Instrument-Details)            | [7.1.0](https://github.com/ISISComputingGroup/IBEX/blob/master/release_notes/Release-Notes-v7.1.0.md) | [#6396](https://github.com/ISISComputingGroup/IBEX/issues/6396) |
A | [ENGINX_SETUP](ENGIN-X-Instrument-Details)      | [7.1.0](https://github.com/ISISComputingGroup/IBEX/blob/master/release_notes/Release-Notes-v7.1.0.md) | |
A | [GEM](GEM-Instrument-Details)                   | [7.1.0](https://github.com/ISISComputingGroup/IBEX/blob/master/release_notes/Release-Notes-v7.0.0.md) | [#5497](https://github.com/ISISComputingGroup/IBEX/issues/5497) [#5342](https://github.com/ISISComputingGroup/IBEX/issues/5342) |
A | [HRPD](HRPD-Instrument-Details)                 | [7.1.0](https://github.com/ISISComputingGroup/IBEX/blob/master/release_notes/Release-Notes-v7.1.0.md) | [#5342](https://github.com/ISISComputingGroup/IBEX/issues/5342) [#6396](https://github.com/ISISComputingGroup/IBEX/issues/6396) |
A | HRPD_SETUP                 | [7.1.0](https://github.com/ISISComputingGroup/IBEX/blob/master/release_notes/Release-Notes-v7.1.0.md) | [#5342](https://github.com/ISISComputingGroup/IBEX/issues/5342) |
A | [IMAT](IMAT-Instrument-Details)                 | [7.4.0](https://github.com/ISISComputingGroup/IBEX/blob/master/release_notes/Release-Notes-v7.4.0.md) | [in position fix](https://github.com/ISISComputingGroup/EPICS-motionSetPoints/pull/20)<br/>[6423](https://github.com/ISISComputingGroup/IBEX/issues/6423)<br/>[ILM200 Protocol Fix](https://github.com/ISISComputingGroup/IBEX/issues/6328)<br/>[#6394](https://github.com/ISISComputingGroup/IBEX/issues/6394)<br/>[TRITON Channel poll rate fix](https://github.com/ISISComputingGroup/IBEX/issues/6484)|
A | [INES](Ines-Instrument-Details)               | [7.1.0](https://github.com/ISISComputingGroup/IBEX/blob/master/release_notes/Release-Notes-v7.1.0.md) | |
. | [INTER](INTER-Instrument-Details)             | [7.4.0](https://github.com/ISISComputingGroup/IBEX/blob/master/release_notes/Release-Notes-v7.4.0.md) | Reflectometry Perspective unhidden in client<br/>[#6394](https://github.com/ISISComputingGroup/IBEX/issues/6394)<br/>[#6423](https://github.com/ISISComputingGroup/IBEX/issues/6423)<br/>[in position fix](https://github.com/ISISComputingGroup/EPICS-motionSetPoints/pull/20)<br/>[#6486](https://github.com/ISISComputingGroup/IBEX/issues/6486)<br/>Hotfix: Default refl parameters to "No Alarm" |
A | [IRIS](IRIS-Instrument-Details)                 | [7.4.0](https://github.com/ISISComputingGroup/IBEX/blob/master/release_notes/Release-Notes-v7.4.0.md) | [#6286](https://github.com/ISISComputingGroup/IBEX/issues/6286)<br/>[in position fix](https://github.com/ISISComputingGroup/EPICS-motionSetPoints/pull/20)<br/>[6423](https://github.com/ISISComputingGroup/IBEX/issues/6423)<br/>[#6394](https://github.com/ISISComputingGroup/IBEX/issues/6394)<br/>[TRITON Channel poll rate fix](https://github.com/ISISComputingGroup/IBEX/issues/6484)<br/>[#6486](https://github.com/ISISComputingGroup/IBEX/issues/6486)<br/>[6451](https://github.com/ISISComputingGroup/IBEX/issues/6451)| 
A | IRIS_SETUP | [7.1.0](https://github.com/ISISComputingGroup/IBEX/blob/master/release_notes/Release-Notes-v7.1.0.md) | |
A | [LARMOR](LARMOR-Instrument-Details)             | [7.4.0](https://github.com/ISISComputingGroup/IBEX/blob/master/release_notes/Release-Notes-v7.4.0.md) | [in position fix](https://github.com/ISISComputingGroup/EPICS-motionSetPoints/pull/20)<br/>[6392](https://github.com/ISISComputingGroup/IBEX/issues/6392)<br/>[6409](https://github.com/ISISComputingGroup/IBEX/issues/6409)<br/>[6414](https://github.com/ISISComputingGroup/IBEX/issues/6414)<br/>[6423](https://github.com/ISISComputingGroup/IBEX/issues/6423)<br/>[CAEN channel names fix](https://github.com/ISISComputingGroup/IBEX/issues/6403)<br/>[#6286](https://github.com/ISISComputingGroup/IBEX/issues/6286)<br/>[#6394](https://github.com/ISISComputingGroup/IBEX/issues/6394)<br/>[#6486](https://github.com/ISISComputingGroup/IBEX/issues/6486)|
A | [LET](LET-Instrument-Details) | [7.4.0](https://github.com/ISISComputingGroup/IBEX/blob/master/release_notes/Release-Notes-v7.4.0.md) | [mclennan homing issue hotfix](https://github.com/ISISComputingGroup/EPICS-motor/commit/e7b4701bb79b7ba8aef21e1a2b57f02ef1046f79)<br/>[#6286](https://github.com/ISISComputingGroup/IBEX/issues/6286)<br/>[#6394](https://github.com/ISISComputingGroup/IBEX/issues/6394)<br/>[TRITON Channel poll rate fix](https://github.com/ISISComputingGroup/IBEX/issues/6484)<br/>[6451](https://github.com/ISISComputingGroup/IBEX/issues/6451)|
A | [LOQ](LOQ-Instrument-Details)                   | [7.4.0](https://github.com/ISISComputingGroup/IBEX/blob/master/release_notes/Release-Notes-v7.4.0.md) | [in position fix](https://github.com/ISISComputingGroup/EPICS-motionSetPoints/pull/20)<br/>[6392](https://github.com/ISISComputingGroup/IBEX/issues/6392)<br/>[6409](https://github.com/ISISComputingGroup/IBEX/issues/6409)<br/>[6414](https://github.com/ISISComputingGroup/IBEX/issues/6414)<br/>[6423](https://github.com/ISISComputingGroup/IBEX/issues/6423)<br/>[#6394](https://github.com/ISISComputingGroup/IBEX/issues/6394)<br/>[#6486](https://github.com/ISISComputingGroup/IBEX/issues/6486)|
A | [MAPS](MAPS-Instrument-Details)             | [7.1.0](https://github.com/ISISComputingGroup/IBEX/blob/master/release_notes/Release-Notes-v7.1.0.md) | [#5497](https://github.com/ISISComputingGroup/IBEX/issues/5497) |
A | [MARI](MARI-Instrument-Details)               | [7.1.0](https://github.com/ISISComputingGroup/IBEX/blob/master/release_notes/Release-Notes-v7.1.0.md) | |
A | [MERLIN](MERLIN-Instrument-Details)             | [7.1.0](https://github.com/ISISComputingGroup/IBEX/blob/master/release_notes/Release-Notes-v7.1.0.md) | [#5497](https://github.com/ISISComputingGroup/IBEX/issues/5497) |
A | [MUONFE](MUON-Front-End-Instrument-Details)     | [7.1.0](https://github.com/ISISComputingGroup/IBEX/blob/master/release_notes/Release-Notes-v7.1.0.md) | |
A |[MUSR](MUSR-Instrument-Details) | [7.4.1](https://github.com/ISISComputingGroup/IBEX/blob/master/release_notes/Release-Notes-v7.4.1.md) | HOTFIX - changed (generated) `zfcntrl.db` to autosave `autofeedback` mode. Autosave and limits on setpoints, configurable stability tolerance on [thurlby](https://github.com/ISISComputingGroup/IBEX/issues/6397)<br/>[CAEN channel names fix](https://github.com/ISISComputingGroup/IBEX/issues/6403)<br/>[TRITON Channel poll rate fix](https://github.com/ISISComputingGroup/IBEX/issues/6484) |
A | [NIMROD](NIMROD-Instrument-Details) | [7.4.0](https://github.com/ISISComputingGroup/IBEX/blob/master/release_notes/Release-Notes-v7.4.0.md) | [in position fix](https://github.com/ISISComputingGroup/EPICS-motionSetPoints/pull/20)<br/>[6423](https://github.com/ISISComputingGroup/IBEX/issues/6423)<br/>[#6394](https://<br/>[TRITON Channel poll rate fix](https://github.com/ISISComputingGroup/IBEX/issues/6484)github.com/ISISComputingGroup/IBEX/issues/6394)<br/>[#6486](https://github.com/ISISComputingGroup/IBEX/issues/6486)|
A | [OSIRIS](Osiris-Instrument-Details)           | [7.4.0](https://github.com/ISISComputingGroup/IBEX/blob/master/release_notes/Release-Notes-v7.4.0.md) | [#6286](https://github.com/ISISComputingGroup/IBEX/issues/6286)<br/>[in position fix](https://github.com/ISISComputingGroup/EPICS-motionSetPoints/pull/20)<br/>[6423](https://github.com/ISISComputingGroup/IBEX/issues/6423)<br/>[#6394](https://github.com/ISISComputingGroup/IBEX/issues/6394)<br/>[TRITON Channel poll rate fix](https://github.com/ISISComputingGroup/IBEX/issues/6484)<br/>[#6486](https://github.com/ISISComputingGroup/IBEX/issues/6486)|
A | [POLARIS](POLARIS-Instrument-Details)           | [7.1.0](https://github.com/ISISComputingGroup/IBEX/blob/master/release_notes/Release-Notes-v7.1.0.md) | [#5342](https://github.com/ISISComputingGroup/IBEX/issues/5342) |
. | [POLREF](POLREF-Instrument-Details)             | [7.2.0](https://github.com/ISISComputingGroup/IBEX/blob/master/release_notes/Release-Notes-v7.2.0.md) | Reflectometry Perspective unhidden in client<br/>[#6394](https://github.com/ISISComputingGroup/IBEX/issues/6394)<br/>Added SMRTMON IOC<br/>Also increase NELEMENTS from 100000 to 4000000 in DAE liveview.cmd|
A | [RIKENFE](RIKEN-Front-End-Instrument-Details)           | [7.1.0](https://github.com/ISISComputingGroup/IBEX/blob/master/release_notes/Release-Notes-v7.1.0.md)  | |
A | [SANDALS](SANDALS-Instrument-Details)             | [7.1.0](https://github.com/ISISComputingGroup/IBEX/blob/master/release_notes/Release-Notes-v7.1.0.md) | [#5497](https://github.com/ISISComputingGroup/IBEX/issues/5497) |
A | SELAB | [7.4.0](https://github.com/ISISComputingGroup/IBEX/blob/master/release_notes/Release-Notes-v7.4.0.md) | [#6394](https://github.com/ISISComputingGroup/IBEX/issues/6394) |
A | SOFTMAT | [7.4.0](https://github.com/ISISComputingGroup/IBEX/blob/master/release_notes/Release-Notes-v7.4.0.md) | [#6394](https://github.com/ISISComputingGroup/IBEX/issues/6394) |
A | [TOSCA](TOSCA-Instrument-Details)               | [7.1.0](https://github.com/ISISComputingGroup/IBEX/blob/master/release_notes/Release-Notes-v7.1.0.md) | |
A | [VESUVIO](VESUVIO-Instrument-Details)           | [7.1.0](https://github.com/ISISComputingGroup/IBEX/blob/master/release_notes/Release-Notes-v7.1.0.md)  | |
A | [ZOOM](ZOOM-Instrument-Details)                 | [7.4.0](https://github.com/ISISComputingGroup/IBEX/blob/master/release_notes/Release-Notes-v7.4.0.md) | [in position fix](https://github.com/ISISComputingGroup/EPICS-motionSetPoints/pull/20)<br/>[6423](https://github.com/ISISComputingGroup/IBEX/issues/6423)<br/>[6392](https://github.com/ISISComputingGroup/IBEX/issues/6392)<br/>[6409](https://github.com/ISISComputingGroup/IBEX/issues/6409)<br/>[6414](https://github.com/ISISComputingGroup/IBEX/issues/6414)<br/>[CAEN channel names fix](https://github.com/ISISComputingGroup/IBEX/issues/6403)<br/>[#6286](https://github.com/ISISComputingGroup/IBEX/issues/6286)<br/>[#6394](https://github.com/ISISComputingGroup/IBEX/issues/6394)<br/>[#6486](https://github.com/ISISComputingGroup/IBEX/issues/6486)|
**TEST** |||
. | DEMO                     | [7.4.0](https://github.com/ISISComputingGroup/IBEX/blob/master/release_notes/Release-Notes-v7.4.0.md) | |
. | SCIDEMO                  | [8.0.0](https://github.com/ISISComputingGroup/IBEX/blob/master/release_notes/Release-Notes-v8.0.0.md) | |
. | NDXTEST1                 | [5.4.0](https://github.com/ISISComputingGroup/IBEX/blob/master/release_notes/Release-Notes-v5.4.0.md) | config not pushed to git |
. | NDXTEST2                 | Unknown | config not pushed to git |
**Part Running (Mini-inst)** |||
1 | [HIFI_CRYOMAG](HIFI_CRYOMAG-Instrument-Details) | *not currently running IBEX* but using EPICS for lvDCOM | None |
1 |[SANS2D](SANS2D-Instrument-Details) | *running mini-inst not currently running IBEX* but using EPICS for the CAEN IOC using release [8.0.0](https://github.com/ISISComputingGroup/IBEX/blob/master/release_notes/Release-Notes-v8.0.0.md). | https://github.com/ISISComputingGroup/EPICS-galil/pull/43/. When migrating check isisicp doesn't [take lots of memory](https://github.com/ISISComputingGroup/ibex_developers_manual/wiki/DAE-Trouble-Shooting#isisicpexe-keeps-allocating-4gb-of-memory-and-then-releasing-it)
. | [OFFSPEC](OFFSPEC-Instrument-Details)            | [6.0.0](https://github.com/ISISComputingGroup/IBEX/blob/master/release_notes/Release-Notes-v6.0.0.md) (mini-inst) running ISISDAE, SECI2IBEX, JSCO4180_01. | [#4720](https://github.com/ISISComputingGroup/IBEX/issues/4720). When migrating check isisicp doesn't [take lots of memory](https://github.com/ISISComputingGroup/ibex_developers_manual/wiki/DAE-Trouble-Shooting#isisicpexe-keeps-allocating-4gb-of-memory-and-then-releasing-it) |
. | [SURF](SURF-Instrument-Details)            | [7.4.0](https://github.com/ISISComputingGroup/IBEX/blob/master/release_notes/Release-Notes-v7.4.0.md) | Reflectometry Perspective unhidden in client<br/>[in position fix](https://github.com/ISISComputingGroup/EPICS-motionSetPoints/pull/20)<br/>[#6394](https://github.com/ISISComputingGroup/IBEX/issues/6394)<br/>[6423](https://github.com/ISISComputingGroup/IBEX/issues/6423)<br/>[#6486](https://github.com/ISISComputingGroup/IBEX/issues/6486) |
. | [SXD](SXD-Instrument-Details) | [5.6.0](https://github.com/ISISComputingGroup/IBEX/blob/master/release_notes/Release-Notes-v5.6.0.md) (mini-inst) running ATTOCUBE. | When migrating check isisicp doesn't [take lots of memory](https://github.com/ISISComputingGroup/ibex_developers_manual/wiki/DAE-Trouble-Shooting#isisicpexe-keeps-allocating-4gb-of-memory-and-then-releasing-it) |
**Part Running (Just small parts)** |||
. | IMAT-UCB | [6.0.0](https://github.com/ISISComputingGroup/IBEX/blob/master/release_notes/Release-Notes-v6.0.0) running pixelman |  |  
**Not Running** |||
. | [CHIPIR](CHIPIR-Instrument-Details) | *not currently running IBEX* | Check isisicp doesn't [take lots of memory](https://github.com/ISISComputingGroup/ibex_developers_manual/wiki/DAE-Trouble-Shooting#isisicpexe-keeps-allocating-4gb-of-memory-and-then-releasing-it) |
. | [WISH](WISH-Instrument-Details) | *not currently running IBEX* | Check isisicp doesn't [take lots of memory](https://github.com/ISISComputingGroup/ibex_developers_manual/wiki/DAE-Trouble-Shooting#isisicpexe-keeps-allocating-4gb-of-memory-and-then-releasing-it) |

[Return to Contents](#tocContents)

<a name="tocReleases"></a>
## Releases ##

See [here](https://github.com/ISISComputingGroup/IBEX#all-releases).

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