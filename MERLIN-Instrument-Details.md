This page collects information that will be useful for the implementation of the IBEX control system on MERLIN.

## Background & Timeline ##
Merlin is a high count rate, medium energy resolution, direct geometry chopper spectrometer on TS1 at ISIS. The [MERLIN](http://www.isis.stfc.ac.uk/instruments/merlin/) web page describes the background to the instrument.

## Control System ##
MERLIN will migrate from the SECI control system to the IBEX control system.

## MERLIN Equipment ##
The equipment listed below is used on MERLIN. Please add new information (e.g. new items of equipment, new notes, information about drivers, etc. to this table).

Manufacturer | Model | Type | Connection | Driver | Notes |
------------ | ------------- | ------------- | ------------- | ------------- | -------------------------------------------
ISIS | DAE 2 | Detector Electronics | Ethernet | | [see DAE note](#noteDAE)
ISIS | TBD | T0 Chopper | TBD |  | [see T0 Chopper note](#noteT0Chopper) |
ISIS | TBD | Disk Chopper | TBD |  | [see Disk Chopper note](#noteDiskChopper) |
ISIS | TBD | Fermi Chopper | TBD |  | [see Fermi Chopper note](#noteFermiChopper) |
ISIS | TBD | Fermi Chopper Lift | TBD |  | [see Fermi Chopper Lift note](#noteFermiLift) |
GALIL | [DMC2280](http://www.galilmc.com/products/dmc-22x0.php) | Motion Controller | Ethernet | [EPICS](http://www.aps.anl.gov/epics/modules/manufacturer.php#Galil%20Motion%20Control) | [see Galil note](#noteGalil) | 
??? | ??? | 1 x 4-blade jaws |  |  | [see Jaws note](#noteJaws)
[Pfeiffer](http://www.pfeiffer-vacuum.com/products/measurement/container.action) | TPG300 | ISIS Vacuum System | RS232 | #216 |[see Pfeiffer note](#notePfeiffer)
Eurotherm | Temperature Controller | All models at ISIS | RS-232 | [EPICS](http://www.aps.anl.gov/epics/modules/manufacturer.php#Eurotherm) | [see Eurotherm  note](#noteEurotherm)
Chell | [CCD100](http://www.chell.co.uk/product_details/flow-products/chell-ccd100) | Pressure Transducer | RS-232 | #1827 | [see Chell note](#noteChell)
Oxford Instruments | Dilution Fridge (Kelvinox) | Cryogenic System |   |  | [see Oxford Instruments note](#noteOxfordInstruments)
Oxford Instruments | Blue Cryostat| Cryogenic System |   |  | [see Oxford Instruments note](#noteOxfordInstruments)
??? | ??? | Pressure Transducer |  |  | [see Paris-Edinburgh Press note](#notePEPress)
??? | ??? | Helium Level Meter |  |  | [see He Level Meter note](#noteHeLM)
??? | ??? | Magnet| | | [see Magnets note](#noteMagnets)
??? | ??? | Raman Spectrometer| | | [see mini-Raman Spectrometer note](#noteRamanSpect)

<a name="noteDAE"></a>
##### Note: DAE #####
Main Detector banks + one working fixed monitor upstream of sample position.

<a name="noteT0Chopper"></a>
##### Note: MERLIN T0 Chopper #####
T0 chopper is generally operated in read-only mode (i.e. visiting scientists should **_never_** change its settings).

<a name="noteDiskChopper"></a>
##### Note: MERLIN Disk Chopper #####
User needs the ability to change speed & phase settings.<br>
At present, scientists often have to press a button on the chopper electronics crate before they can change the settings.  It would be helpful if this was no longer the case (i.e. design IOC to eliminate this extra step, if possible).

<a name="noteFermiChopper"></a>
##### Note: MERLIN Fermi Chopper #####
The Fermi chopper on MERLIN is primarily controlled via scripts.  Scripts are used to calculate the speed & phase (this could be folded into IOC).  The OPI should merely display the speed & phase, not allow the user to change them.<br>
Current system exhibits odd behaviour at 600Hz - see if we can fix this when migrating to IBEX.<br>
Fermi chopper has a bespoke drive (Julich?)

<a name="noteFermiLift"></a>
##### Note: MERLIN Fermi Chopper Lift #####
A lift is used to raise/lower the Femi chopper.  Raised means the Fermi chopper is in the beam; lowered means it is out of the beam. is primarily controlled via scripts.<br>
Fermi chopper must not be operated (i.e. it must not be spinning) when it is in the lowered position.

<a name="noteGalil"></a>
##### Note: Galil #####
Galils are used to drive the jaws.

<a name="noteJaws"></a>
##### Note: Jaws #####
Single 4-blade jaw-set.  Jaws are driven by Galils. 

<a name="notePfeiffer"></a>
##### Note: Pfeiffer #####
[Model TPG 300](https://www.pfeiffer-vacuum.com/en/products/measurement/modulline/controllers/?detailPdoId=3407), used for vacuum system read-back.

<a name="noteEurotherm"></a>
##### Note: Eurotherm #####
Three Eurotherms in use on MERLIN.  Used to control temperature of all top-loading CCRs, Orange cryostats, heaters and furnaces.

## MERLIN SECI Configs ##
MERLIN has a number of SECI configurations, which need to be migrated.

## MERLIN Genie Scripts ##
The critical OpenGenie scripts, for initialisation and focussing, are in `C:\\OG` (duplicated, more or less, in `C:\\scripts\OG`)

MERLIN has a number of instrument specific Genie scripts.. These need to be to genie_python.

## MERLIN Notes ##
Add any notes about special items of equipment, setup or conditions on MERLIN that might impact the deployment and configuration of IBEX.
