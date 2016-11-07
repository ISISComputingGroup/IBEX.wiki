Welcome to the IBEX/ICP wiki!  

These pages are used to document information about the IBEX project (formerly known as the Instrument Control Project) at ISIS.  If you are looking for information about developing for or with IBEX, please consult the [IBEX Developer's Manual](https://github.com/ISISComputingGroup/ibex_developers_manual/wiki).  If you are looking for the IBEX user manual or related end-user documentation, please consult the [IBEX User Manual](https://github.com/ISISComputingGroup/ibex_user_manual/wiki).

## Project Vision ##
The objective of the IBEX/ICP project is to create a new control system for the neutron & muon instruments at ISIS.  The new control system will employ a modern, layered and distributed architecture, enabling the development of loosely-coupled client and server applications.  Device control and business logic will reside in the server applications.  The new control system, called IBEX, will be based on EPICS and related technologies.  In due course, IBEX will replace SECI, the current instrument control system used at ISIS.

## Instrument Information ##
IBEX is all about controlling instruments.  In this section we document information about individual instruments.  IBEX is expected to provide support for the instrument described below.

Instrument Details | Currently Running  | Notes
------------------ | ---------------------------------------------- | -------------
                     DEMO                        | [Release 2.1.0](ReleaseNotes_v2.1.0)| testing - with local built FINS, hotfixed blockserver(1774) |
                     NDXIRISTEST                 | [Release 2.2.0](ReleaseNotes_v2.2.0)| testing - with local built FINS, hotfixed blockserver(1774) |
[[ALF|ALF-Instrument-Details]]                   | *unknown*                    | None |
[[CHIPIR|CHIPIR-Instrument-Details]]             | *not currently running IBEX* | None |
[[IMAT|IMAT-Instrument-Details]]                 |  [Release 2.1.0](ReleaseNotes_v2.1.0) | 1. [[Perform IRIS-Additions on 2.1.0 on IMAT|https://github.com/ISISComputingGroup/IBEX/issues/1587]]<br> 2. Add choppers back in <br> 3. [[DB Server lock connection|https://github.com/ISISComputingGroup/EPICS-inst_servers/pull/85]] |
[[IRIS|IRIS-Instrument-Details]]                 | [Release 2.1.0](ReleaseNotes_v2.1.0) | 1. [[IRIS-Additions on 2.1.0|https://github.com/ISISComputingGroup/IBEX/issues/1587]] <br> 2. Set Eurotherm auto start to 0 (see [[1630|https://github.com/ISISComputingGroup/IBEX/issues/1630]]) <br> 3. Updated the client to [[2.1.0.IRIS|https://github.com/ISISComputingGroup/ibex_gui/releases/tag/v2.1.0.IRIS]] manual local build and deploy <br> 4. [[DB Server lock connection|https://github.com/ISISComputingGroup/EPICS-inst_servers/pull/85]] <br> 5. [[1703|https://github.com/ISISComputingGroup/IBEX/issues/1703]] <br> 6.[[1708|https://github.com/ISISComputingGroup/IBEX/issues/1708]]|
[[LARMOR|LARMOR-Instrument-Details]]             | [Release 2.1.0](ReleaseNotes_v2.1.0)| 1. [[Ticket|https://github.com/ISISComputingGroup/IBEX/issues/1553]] <br> 2. [[DB Server lock connection|https://github.com/ISISComputingGroup/EPICS-inst_servers/pull/85]]|
[[OSIRIS|OSIRIS-Instrument-Details]]             | *not currently running IBEX* | None |
[[SANS2D|SANS2D-Instrument-Details]] | *not currently running IBEX* but using EPICS for the CAEN IOC| None |
                     WISH                        | *not currently running IBEX* | None |
[[VESUVIO|VESUVIO-Instrument-Details]]             | *not currently running IBEX* | None |
[[ZOOM|ZOOM-Instrument-Details]]                 | [[d74f349|Releases#d74f349]] | None |
[[MUONFE|MUONFE-Instrument-Details]]             | [[2.0.0.1a59]] | [[Changes to the current and voltage displays for the Danfysiks|https://github.com/ISISComputingGroup/IBEX/issues/1597]] [[Other changes to the Danfysiks for functionality|https://github.com/ISISComputingGroup/IBEX/issues/1599]] |
[[HIFI_CRYOMAG|HIFI_CRYOMAG-Instrument-Details]] | *not currently running IBEX* but using EPICS for lvDCOM | None |

## Releases

| Version | Date (Created)       |IBEX Server | IBEX GUI  | Genie Python |Release Notes | 
| ------- | ---------- | -----      | ------------  | -------- | -------- |
| V2.2.0 Candidate  | 04-11-2016 | [dfc245 (BUILD 21)](https://github.com/ISISComputingGroup/EPICS/tree/dfc245743d4eec78fb900a6c58f80fa37f7f5bcc) | [55a457 (Build 38)](https://github.com/ISISComputingGroup/ibex_gui/tree/55a457e37fcaacdf6a7dc7a66c6140bc985929d4) | [cea64c (BUILD 45)](https://github.com/ISISComputingGroup/genie_python/tree/cea64c85ba23382e91e8e325d9e919ef71deaf5d)  | [Release Notes v2.2.0](Release-Notes-v2.2.0) | 
| V2.1.0.IRIS  | 26-09-2016 | - | [916433 (Build local)](https://github.com/ISISComputingGroup/ibex_gui/releases/tag/v2.1.0.IRIS) | - | [ReleaseNotes V2.1.0.IRIS](ReleaseNotes_V2.1.0.IRIS) | 
| V2.1.0  | 08-09-2016 | [d2ec6b (BUILD 1251)](https://github.com/ISISComputingGroup/EPICS/tree/d2ec6b5891c681676a8705dbe793c6433f8eeeb1) | [14af23 (Build 562)](https://github.com/ISISComputingGroup/ibex_gui/tree/14af23ee7d895e17ad16a3888cab2cb0dd697072) | [4591719 (BUILD 213)](https://github.com/ISISComputingGroup/genie_python/tree/4591719)  | [ReleaseNotes V2.1.0](ReleaseNotes_V2.1.0) | 
| V2.0.0  | 27-06-2016 | [f5ca968 (BUILD 1179)](https://github.com/ISISComputingGroup/EPICS/tree/f5ca968) | [2a93a48 (BUILD 482)](https://github.com/ISISComputingGroup/ibex_gui/tree/2a93a48919841d077b907b62aa6cdc0e6fcff24a) | [fa85872 (BUILD 194)] (https://github.com/ISISComputingGroup/genie_python/tree/fa858726f9b7b1d24b11da196bf7a666195e5b3a ) | [ReleaseNotes V2.0.0](ReleaseNotes_V2.0.0) | 
| V1.0.0  | anything before 2.0.0 | 
| [2d6c5ca](https://github.com/ISISComputingGroup/EPICS/tree/2d6c5ca)  | 01/06/2016  | BUILD 1151 | | |   |
| Development | ongoing | | | | [Release Notes Dev](ReleaseNotes_Dev) |

## Information about Specific Instrument Devices ##
In this section we document information about specific devices attached to individual instruments.

1. [Two Tier Sample Changer](https://github.com/ISISComputingGroup/IBEX/wiki/TwoTierSampleChanger)
1. [Motion Control: Set Points & Limits](https://github.com/ISISComputingGroup/IBEX/wiki/Motion-Control)
1. [ALF Goniometer Axes](https://github.com/ISISComputingGroup/IBEX/wiki/ALF-Goniometer-Axes)