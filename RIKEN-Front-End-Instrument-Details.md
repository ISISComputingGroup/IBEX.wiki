This page contains information pertinent to the automation of the RIKEN Front End Beamline Control at ISIS.

## Background ##
ISIS have taken over management of the RIKEN facility at ISIS.  Various systems on the RIKEN facility are being upgraded over time.

## Control System ##
Control of the RIKEN Front End hardware will be migrated to IBEX in a series of phases.  Therefore, there will be a period of mixed operation, in which some devices will be controlled via the existing RIKEN control system and others are controlled by IBEX.

## Timeline ##
| Task/Event | Date | Notes |
| --- | --- | --- |
| PSU control | Summer 2018 | Upgrade PSU control.  See [#2813](https://github.com/ISISComputingGroup/IBEX/issues/2813), [#3150](https://github.com/ISISComputingGroup/IBEX/issues/3150). |
| ARGUS Magnets | Summer 2018 | Changes to ARGUS magnets (no further details). |
| Replace PLC | Easter 2019 | Preferred replacement PLC is a [Schneider Modicon M580 - ePac](https://www.schneider-electric.co.uk/en/product-range/62098-modicon-m580---epac). |
| Mitsubishi PSU | No date yet | Part of cryogenics system.  May be controlled via its own dedicated PC. |

## Equipment ##
At present (June 2018), there are limited details about the hardware on the RIKEN front end.  The table below capotures what we know.  It should be updated as we find out more.

| Manufacturer | Model | Type | Connection | Driver | Notes |
| --- | --- | --- | --- | --- | --- |
| Danfysik | XXXX | PSU | RS232 | DFKPS | We have IOCs for Danfysik PSUs already.  Check if they are suitable.  Will eventually be replaced. |
| GEC | XXXX | PSU | RS232 | ??? | We currently treat these as if they are Danfysik devices. Will eventually be replaced. |
| Schneider | ???? | PLC | RS232 | ModbusRTU | PLC is, or is similar to, a [Schneider Electric Quantum PLC](https://www.schneider-electric.co.uk/en/product-range-download/538-modicon-quantum). |
| | | Kicker | ??? | | Currently not functional.  No immediate plans to make it so. |
| | | Separator | ??? | | Separator PSUs are due to be replaced (no timescale yet) |
| Pfeiffer | TPG300 | Vacuum Monitor | RS232 | TPG300 | There are ~7 of these.  Assumed to have RS232 cards. |
| Pfeiffer | TCP350 | Turbo Pump | TCP/IP | TCP350 | |
| | | Valve Control | via PLC | | This is the monitoring of various valves |
| Galil | DMC2280 | Motor Controller | Ethernet | EPICS | |

