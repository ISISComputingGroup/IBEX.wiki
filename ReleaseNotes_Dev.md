These changes in software but still on a branch. Once they have been reviewed and merged these tickets will be put on the [Release Notes Master page](ReleaseNotes_Master)

## Update Information

As of [#4112](https://github.com/ISISComputingGroup/IBEX/issues/4112) GEM will need the `jaws.cmd` updated in `C:\Instrument\settings` to that in `EPICS\support\motorExtensions`.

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
|[#4045](https://github.com/ISISComputingGroup/IBEX/issues/4045)| Minor | Reflectometry: revert motor velocities after move |
|[#4386](https://github.com/ISISComputingGroup/IBEX/issues/4386)| Minor | POLARIS: Address T0 chopper comms issues |
|[#4147](https://github.com/ISISComputingGroup/IBEX/issues/4147)| Patch | Added system tests for waitfor_block. |
|[#4112](https://github.com/ISISComputingGroup/IBEX/issues/4112)| Minor | Added support for NIMROD jaws manager |
|[#4414](https://github.com/ISISComputingGroup/IBEX/issues/4414)| Minor | IBEX GUI: Added ability to view configs and components without edit access. |
|[#4408](https://github.com/ISISComputingGroup/IBEX/issues/4408)| Minor | Experiment database populator: reduced calls to BusApps. |
|[#3991](https://github.com/ISISComputingGroup/IBEX/issues/3991)| Minor | Added integration tests for beckhoff motion controllers. |
|[#4308](https://github.com/ISISComputingGroup/IBEX/issues/4308)| Minor | Matplotlib: Old plots are closed when over the limit. |
|[#3585](https://github.com/ISISComputingGroup/IBEX/issues/3585)| Minor | IBEX GUI: Graphs now auto-scale once when opened. |
|[#3784](https://github.com/ISISComputingGroup/IBEX/issues/3784)| Minor | IOC, IBEX GUI. TTI355 PSU now supported with IOC and OPI. |
|[#4306](https://github.com/ISISComputingGroup/IBEX/issues/4306)| Minor | Theta readback works when there is a detector offset |
|[#4164](https://github.com/ISISComputingGroup/IBEX/issues/4164)| Minor | Add IBEX script generator build framework |
|[#2705](https://github.com/ISISComputingGroup/IBEX/issues/2705)| Minor | IBEX GUI: Added the ability to filter the journal table. |
|[#3778](https://github.com/ISISComputingGroup/IBEX/issues/3778)| Patch | IBEX GUI: Fixed bug where block tool-tips incorrectly displayed "disconnected". |

Change Types: 

* Major - Backward compatible breaking change
* Minor - Change in API/functionality
* Patch - Bug fix no change in functionality
