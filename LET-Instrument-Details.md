This page collects information that will be useful for the implementation of the IBEX control system on LET.

## Background & Timeline ##
LET is a cold neutron multi-chopper spectrometer on TS2 at ISIS. The [LET](http://www.isis.stfc.ac.uk/instruments/let/let6414.html) web page describes the background to the instrument.

## Control System ##
LET will migrate from the SECI control system to the IBEX control system - date TBD.
LET does currently use IBEX to control its SKF choppers (but that's all).

## LET Equipment ##
The equipment listed below is used on LET. Please add new information (e.g. new items of equipment, new notes, information about drivers, etc. to this table).

Manufacturer | Model | Type | Connection | Driver | Notes |
------------ | ------------- | ------------- | ------------- | ------------- | -------------------------------------------
ISIS | DAE 2 | Detector Electronics | Ethernet | | [see DAE note](#noteDAE)
ISIS | TBD | Disk Chopper | TBD |  | [see High-Speed SKF Disk Chopper note](#noteHSSKFChopper) |
ISIS | TBD | Disk Chopper | TBD |  | [see High-Speed Astrium Disk Chopper note](#noteHSAstriumChopper) |
ISIS | TBD | Disk Chopper | TBD |  | [see ISIS Chopper note](#noteISISChopper) |
??? | TBD | Motion Controller | RS232 | EPICS | [see Motion Controller note](#noteMotCtrl) | 
??? | ??? | 2 x 4-blade jaws |  |  | [see Jaws note](#noteJaws)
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

<a name="noteHSSKFChopper"></a>
##### Note: High-Speed SKF Disk Chopper #####
LET currently has 2 high-speed SKF choppers (same as IMAT).  These are currently controlled using a mini-IBEX system.

<a name="noteHSAstriumChopper"></a>
##### Note: High-Speed Astrium Disk Chopper #####
LET currently has 2 high-speed Astrium choppers.  These are due to be replaced by 2 new SKF choppers with 9-12 months (from September 2017).

<a name="noteISISChopper"></a>
##### Note: ISIS Disk Chopper #####
LET currently has 1 ISIS chopper.  Need to discover whether this is a Mk2 or Mk3 chopper.

<a name="noteMotCtrl"></a>
##### Note: Motion Controller #####
Provide information about motion controllers here.

<a name="noteJaws"></a>
##### Note: Jaws #####
Provide information about Jaw sets here.

<a name="notePfeiffer"></a>
##### Note: Pfeiffer #####
[Model TPG 300](https://www.pfeiffer-vacuum.com/en/products/measurement/modulline/controllers/?detailPdoId=3407), used for vacuum system read-back.  May actually be read back via PLC (same PLC that controls the Fermi Chopper Lift).

<a name="noteEurotherm"></a>
##### Note: Eurotherm #####
Eurotherms in use on LET.  Used to control temperature of all top-loading CCRs, Orange cryostats, heaters and furnaces.

<a name="noteMcLennan"></a>
##### Note: McLennan #####
1. One McLennan is used to control the rotating centre-stick, McLennan-Newport Rotation Stage
   1. Typically used to rotate sample (about vertical axis) into position and hold for periods of several minutes to several hours before moving on to next measurement.<br>

<a name="noteNeocera"></a>
##### Note: Neocera #####
Neocera is used only occasionally.  [Neocera LTC-21 Manual](http://www.learningace.com/doc/1930968/c158a999ade262112ff5748f23dbcb60/ltc-21-manual)

## LET SECI Configs ##
LET has a number of SECI configurations, which need to be migrated.

## LET Genie Scripts ##
LET has a number of instrument specific Genie scripts. These need to be migrated to genie_python.

## LET Notes ##
Add any notes about special items of equipment, setup or conditions on LET that might impact the deployment and configuration of IBEX.
