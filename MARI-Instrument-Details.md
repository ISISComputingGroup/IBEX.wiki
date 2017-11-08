This page collects information that will be useful for the implementation of the IBEX control system on MARI.

## Background & Timeline ##
MARI is a chopper spectrometer on TS1 at ISIS. The [MARI](http://www.isis.stfc.ac.uk/instruments/mari/) web page describes the background to the instrument.

## Control System ##
MARI will migrate from the SECI control system to the IBEX control system.

## MARI Equipment ##
The equipment listed below is used on MARI. Please add new information (e.g. new items of equipment, new notes, information about drivers, etc. to this table).

Manufacturer | Model | Type | Connection | Driver | Notes |
------------ | ------------- | ------------- | ------------- | ------------- | -------------------------------------------
ISIS | DAE 2 | Detector Electronics | Ethernet | | [see DAE note](#noteDAE)
ISIS | MK3| T0 Chopper | N/C |  | [see T0 Chopper note](#noteT0Chopper) |
ISIS | MK3 | Disk Chopper | Ethernet | EPICS | [see Disk Chopper note](#noteDiskChopper) |
FZJ | Digital Drive | Fermi Chopper | Ethernet | TBD | [see Fermi Chopper note](#noteFermiChopper) |
??? | TBD | Fermi Chopper Lift | TBD |  | [see Fermi Chopper Lift note](#noteFermiLift) |
LINMOT Jaws | TBD | Motion Controller | RS232 | EPICS | [see LinMot note](#noteLinMot) | 
[Pfeiffer](http://www.pfeiffer-vacuum.com/products/measurement/container.action) | TPG300 | ISIS Vacuum System | RS232 | [#216](https://github.com/ISISComputingGroup/IBEX/issues/216) |[see Pfeiffer note](#notePfeiffer)
Eurotherm | Temperature Controller | All models at ISIS | RS-232 | [EPICS](http://www.aps.anl.gov/epics/modules/manufacturer.php#Eurotherm) | [see Eurotherm  note](#noteEurotherm)
McLennan | PM600 | Motion Controller | RS-232 | [EPICS](http://www.aps.anl.gov/epics/modules/manufacturer.php#McLennan%20Servo%20Supplies) | [see McLennan note](#noteMcLennan)
ISIS| | Sample Changer | via McLennan | | [see Sample Changer note](#noteSampleChanger)
??? | ??? | Heater | RS-232 | | controlled via Eurotherm
ISIS | RAL | Furnaces | N/A | | controlled via Eurotherm
Neocera | LTC-21 | Temperature Controller | RS-232 | [#1828](https://github.com/ISISComputingGroup/IBEX/issues/1828) | [see Neocera note](#noteNeocera)

<a name="noteDAE"></a>
##### Note: DAE #####
Main Detector banks + several fixed monitors.

<a name="noteT0Chopper"></a>
##### Note: MARI T0 Chopper #####
T0 chopper is generally operated in read-only mode (i.e. visiting scientists should **_never_** change its settings).<br>
T0 is an ISIS MK3 chopper.

<a name="noteDiskChopper"></a>
##### Note: MARI Disk Chopper #####
This will be a double-disc chopper, so two channels.  User needs the ability to change speed & phase settings.<br>
Disk Chopper is an ISIS MK3 chopper.

<a name="noteFermiChopper"></a>
##### Note: MARI Fermi Chopper #####

<a name="noteLinMot"></a>
##### Note: LinMot #####
LinMots are used to drive the jaws.  There are two 4-blade sets: one named "fermi" and the other "sample" which relate to their positions in the beamline.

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

<a name="noteNeocera"></a>
##### Note: Neocera #####
Neocera is used only occasionally.  [Neocera LTC-21 Manual](http://www.learningace.com/doc/1930968/c158a999ade262112ff5748f23dbcb60/ltc-21-manual)

## MARI SECI Configs ##
MAPS has a number of SECI configurations, which need to be migrated.

## MARI Genie Scripts ##
Critical OpenGenie scripts for initialisation and focussing.

MARI has a number of instrument specific Genie scripts. These need to be migrated to genie_python.

## MARI Notes ##
Add any notes about special items of equipment, setup or conditions on MAPS that might impact the deployment and configuration of IBEX.

