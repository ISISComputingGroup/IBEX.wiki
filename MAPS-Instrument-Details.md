This page collects information that will be useful for the implementation of the IBEX control system on MAPS.

## Background & Timeline ##
MAPS is a chopper spectrometer on TS1 at ISIS. The [MAPS](http://www.isis.stfc.ac.uk/instruments/maps/) web page describes the background to the instrument.

## Control System ##
MAPS will migrate from the SECI control system to the IBEX control system.

## MAPS Equipment ##
The equipment listed below is used on MERLIN. Please add new information (e.g. new items of equipment, new notes, information about drivers, etc. to this table).

Manufacturer | Model | Type | Connection | Driver | Notes |
------------ | ------------- | ------------- | ------------- | ------------- | -------------------------------------------
ISIS | DAE 2 | Detector Electronics | Ethernet | | [see DAE note](#noteDAE)
ISIS | TBD | T0 Chopper | TBD |  | [see T0 Chopper note](#noteT0Chopper) |
ISIS | TBD | Disk Chopper | TBD |  | [see Disk Chopper note](#noteDiskChopper) |
FZJ | TBD | Fermi Chopper | TBD |  | [see Fermi Chopper note](#noteFermiChopper) |
??? | TBD | Fermi Chopper Lift | TBD |  | [see Fermi Chopper Lift note](#noteFermiLift) |
LINMOT | TBD | Motion Controller | RS232 | EPICS | [see LinMot note](#noteLinMot) | 
HEASON? | ??? | 2 x 4-blade jaws |  |  | [see Jaws note](#noteJaws)
[Pfeiffer](http://www.pfeiffer-vacuum.com/products/measurement/container.action) | TPG300 | ISIS Vacuum System | RS232 | [#216](https://github.com/ISISComputingGroup/IBEX/issues/216) |[see Pfeiffer note](#notePfeiffer)
Eurotherm | Temperature Controller | All models at ISIS | RS-232 | [EPICS](http://www.aps.anl.gov/epics/modules/manufacturer.php#Eurotherm) | [see Eurotherm  note](#noteEurotherm)
McLennan | PM600 | Motion Controller | RS-232 | [EPICS](http://www.aps.anl.gov/epics/modules/manufacturer.php#McLennan%20Servo%20Supplies) | [see McLennan note](#noteMcLennan)
ISIS| | Sample Changer | via McLennan | | [see Sample Changer note](#noteSampleChanger)
Sumitomo | 4K 100mm TL GM | Top-Loading Closed Cycle Refrigerator | | | [see Sumitomo note](#noteSumitomo)
ILL?| Orange Cryostat | Cryogenic System | RS-232 | | [see Orange Cryostat note](#noteOrangeCryostat)
??? | ??? | Heater | RS-232 | | controlled via Eurotherm
ISIS | RAL | Furnaces | N/A | | controlled via Eurotherm
Neocera | LTC-21 | Temperature Controller | RS-232 | [#1828](https://github.com/ISISComputingGroup/IBEX/issues/1828) | [see Neocera note](#noteNeocera)

<a name="noteDAE"></a>
##### Note: DAE #####
Main Detector banks + several fixed monitors.

<a name="noteT0Chopper"></a>
##### Note: MAPS T0 Chopper #####
T0 chopper is generally operated in read-only mode (i.e. visiting scientists should **_never_** change its settings).<br>
T0 is an ISIS Mk2 chopper.

<a name="noteDiskChopper"></a>
##### Note: MAPS Disk Chopper #####
User needs the ability to change speed & phase settings.  Also provide the ability to park the disc.<br>
Disk Chopper is an ISIS Mk2 chopper.<br>
At present, scientists often have to press a button on the chopper electronics crate before they can change the settings.  It would be helpful if this was no longer the case (i.e. design IOC to eliminate this extra step, if possible).
We believe this "button" is the local vs computer-control switch.  If set to local, the chopper can only be controlled by the control panel on the crate.  If set to computer-control, IBEX can control the chopper.  Unfortunately, the chopper control system does not serve up the state of the local vs computer-control switch.

<a name="noteFermiChopper"></a>
##### Note: MAPS Fermi Chopper #####
The fermi chopper is a Jülich model (FZJ - Forschungszentrum Jülich) - custom built for ISIS (therefore unique, although very similar to models installed on MAPS and MARI).  A copy of the communications manual (PDF) is [here](http://www.facilities.rl.ac.uk/isis/computing/ICPdiscussions/MERLIN/Fermi%20Chopper%20Communications%20Protocol.pdf) and the operating manual [here](http://www.facilities.rl.ac.uk/isis/computing/ICPdiscussions/MERLIN/Fermi%20Chopper%20Operating%20Manual.pdf).<br>
The control program will need to include various safety-critical condition monitoring routines (e.g. overspeed, bearing voltage out-of-range).  There are some aspects of the control system which are specific to MERLIN and will need to be incorporated into the IOC.  Ideally, they would be modular (e.g. macro, configuration file) so that the main program would be compatible between the three systems (MERLIN, MAPS, MARI).  David Keymer wrote the original VIs, which are a useful reference.<br>
The Fermi chopper on MAPS is primarily controlled via scripts.  Scripts are used to calculate the speed & phase, based on the energy and frequency (this calculation could be folded into IOC).  The OPI should merely display the energy, frequency, speed & phase, not allow the user to change them. <br>
Ideally, the Fermi Chopper should have a hierarchy of OPIs - at least, Simple UI (user) & Complex UI (manager).  The current VI has too many details on it - instrument scientists would like to hide these.  Talk with the instrument scientist about what is important when we design the IOC & OPI(s).

<a name="noteFermiLift"></a>
##### Note: MAPS Fermi Chopper Lift #####
A lift is used to raise/lower the Femi chopper.  Lowered means the Fermi chopper is in the beam; raised means it is out of the beam.  It would be helpful if the lift can report its status to the IBEX GUI.<br>
Lift is controlled by a PLC, therefore IBEX can report status of lift by interrogating the PLC.  IBEX will not be able to change the lift position - that will have to be done on the PLC control panel.  Make/type of PLC - to be determined.<br>
Given the above, the requirement that "The Fermi chopper must not be operated (i.e. it must not be spinning) when it is in the raised position.  Lift controls should not be accessible to the user." is automatically satisfied.<br>

<a name="noteLinMot"></a>
##### Note: LinMot #####
LinMots are used to drive the jaws.

<a name="noteJaws"></a>
##### Note: Jaws #####
There are two 4-blade sets: one named "fermi" and the other "sample" which relate to their positions in the beamline..  Jaws are driven by LinMots.<br>

<a name="notePfeiffer"></a>
##### Note: Pfeiffer #####
[Model TPG 300](https://www.pfeiffer-vacuum.com/en/products/measurement/modulline/controllers/?detailPdoId=3407), used for vacuum system read-back.  May actually be read back via PLC (same PLC that controls the Fermi Chopper Lift).

<a name="noteEurotherm"></a>
##### Note: Eurotherm #####
Eurotherms in use on MAPS.  Used to control temperature of all top-loading CCRs, Orange cryostats, heaters and furnaces.

<a name="noteMcLennan"></a>
##### Note: McLennan #####
1. One McLennan is used to control the rotating centre-stick, McLennan-Newport Rotation Stage
   1. Typically used to rotate sample (about vertical axis) into position and hold for periods of several minutes to several hours before moving on to next measurement.<br>

<a name="noteSumitomo"></a>
##### Note: Sumitomo #####
MERLIN has a dedicated SUMITOMO 4K 100mm TL GM CCR: [CCR-62](http://www.isis.stfc.ac.uk/sample-environment/low-temperature/ccrs/ccr-parameters---pdf9787.pdf). Not directly computer-controlled  - controlled via Eurotherm.

<a name="noteOrangeCryostat"></a>
##### Note: Orange Cryostat #####
MERLIN will soon have a dedicted Orange Cryostat: [models](http://www.isis.stfc.ac.uk/sample-environment/low-temperature/cryostats/cryostats8445.html) to be determined.  Eurotherm controlled.

<a name="noteNeocera"></a>
##### Note: Neocera #####
Neocera is used only occasionally.  [Neocera LTC-21 Manual](http://www.learningace.com/doc/1930968/c158a999ade262112ff5748f23dbcb60/ltc-21-manual)

## MAPS SECI Configs ##
MAPS has a number of SECI configurations, which need to be migrated.

## MAPS Genie Scripts ##
Critical OpenGenie scripts for initialisation and focussing.

MAPS has a number of instrument specific Genie scripts. These need to be migrated to genie_python.

## MAPS Notes ##
Add any notes about special items of equipment, setup or conditions on MAPS that might impact the deployment and configuration of IBEX.
