Welcome to the IBEX/ICP wiki!  

These pages are used to document information about the IBEX project (formerly known as the Instrument Control Project) at ISIS.  If you are looking for information about developing for or with IBEX, please consult the [IBEX Developer's Manual](https://github.com/ISISComputingGroup/ibex_developers_manual/wiki).  If you are looking for the IBEX user manual or related end-user documentation, please consult the [IBEX User Manual](https://github.com/ISISComputingGroup/ibex_user_manual/wiki).

## Project Vision ##
The objective of the IBEX/ICP project is to create a new control system for the neutron & muon instruments at ISIS.  The new control system will employ a modern, layered and distributed architecture, enabling the development of loosely-coupled client and server applications.  Device control and business logic will reside in the server applications.  The new control system, called IBEX, will be based on EPICS and related technologies.  In due course, IBEX will replace SECI, the current instrument control system used at ISIS.

## Instrument Information ##
IBEX is all about controlling instruments.  In this section we document information about individual instruments.  IBEX is expected to provide support for the instrument described below.

Instrument Details | Currently Running ([[Build Number|Releases]])  | Notes
------------------ | ---------------------------------------------- | -------------
                     DEMO                        | [Release 2.1.0](ReleaseNotes_v2.1.0)| testing |
                     NDXIRISTEST                 | [Release 2.1.0](ReleaseNotes_v2.1.0)| testing |
[[ALF|ALF-Instrument-Details]]                   | *unknown*                    | None |
[[LARMOR|LARMOR-Instrument-Details]]             | [Release 2.1.0](ReleaseNotes_v2.1.0) | Changes: 1. DFK baudrate set to 112500, 2. Mercury Labview config set to 6, 3. Edit chopper start, uncomment choopers so they start |
[[CHIPIR|CHIPIR-Instrument-Details]]             | *not currently running IBEX* | None |
[[OSIRIS|OSIRIS-Instrument-Details]]             | *not currently running IBEX* | None |
[[IMAT|IMAT-Instrument-Details]]                 | [[b1d0762|Releases#b1d0762]] | None |
                     WISH                        | *not currently running IBEX* | None |
[[IRIS|IRIS-Instrument-Details]]                 | [Release 2.1.0](ReleaseNotes_v2.1.0) | None |
[[ZOOM|ZOOM-Instrument-Details]]                 | [[d74f349|Releases#d74f349]] | None |
[[MUONFE|MUONFE-Instrument-Details]]             | [[277383f|Releases#277383f]] | None |
[[HIFI_CRYOMAG|HIFI_CRYOMAG-Instrument-Details]] | *not currently running IBEX* | None |

## Information about Specific Instrument Devices ##
In this section we document information about specific devices attached to individual instruments.

1. [Two Tier Sample Changer](https://github.com/ISISComputingGroup/IBEX/wiki/TwoTierSampleChanger)
1. [Motion Control: Set Points & Limits](https://github.com/ISISComputingGroup/IBEX/wiki/Motion-Control)
1. [ALF Goniometer Axes](https://github.com/ISISComputingGroup/IBEX/wiki/ALF-Goniometer-Axes)