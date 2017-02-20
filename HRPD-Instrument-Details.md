This page collects information that will be useful for the implementation of the IBEX control system on HRPD.
## Background & Timeline ##
HRPD, the High Resolution Powder Diffractometer is an instrument on TS1 at ISIS.  It is the highest resolution neutron powder diffractometer of its type in the world.  The [HRPD](http://www.isis.stfc.ac.uk/instruments/hrpd/hrpd.html) web page describes the background to the instrument.

## Control System ##
HRPD will migrate from the SECI control system to the IBEX control system.

## HRPD Equipment ##
The equipment listed below is used on HRPD. Please add new information (e.g. new items of equipment, new notes, information about drivers, etc. to this table).

Manufacturer | Model | Type | Connection | Driver | Notes |
------------ | ------------- | ------------- | ------------- | ------------- | -------------------------------------------
ISIS | DAE 2 | Detector Electronics | Ethernet | | [see DAE note](#noteDAE)
GALIL | [DMC2280](http://www.galilmc.com/products/dmc-22x0.php) | Motion Controller | Ethernet | [EPICS](http://www.aps.anl.gov/epics/modules/manufacturer.php#Galil%20Motion%20Control) | [see Galil note](#noteGalil) | 
  |  | 1 x 4-blade jaws |  |  | [see Jaws note](#noteJaws)
??? | ??? | Intermediate Shutter |  | | [see Intermediate Shutter note](#noteIMShutter) |
ISIS | Mk3 Chopper | Chopper | Ethernet/.NET | #169 | [see Mk3 Chopper note](#noteMk3Chopper) |
[Pfeiffer](http://www.pfeiffer-vacuum.com/products/measurement/container.action) | TPG300 | ISIS Vacuum System | RS232 | #216 |[see Pfeiffer note](#notePfeiffer)
[Pfeiffer](http://www.pfeiffer-vacuum.com/products/measurement/container.action) | TPG26x | Gas Handling System | RS232 | #1411 |[see Pfeiffer note](#notePfeiffer)
Eurotherm | Temperature Controller | All models at ISIS | RS-232 | [EPICS](http://www.aps.anl.gov/epics/modules/manufacturer.php#Eurotherm) | [see Eurotherm  note](#noteEurotherm)
Chell | CCD100 | Pressure Transducer | RS-232 | #1827 | [see Chell note](#noteChell)
Eurotherm | Temperature Controller | All models at ISIS | RS-232 | [EPICS]
Oxford Instruments | Dilution Fridge (Kelvinox) | Cryogenic System |   |  | [see Oxford Instruments note](#noteOxfordInstruments)
Oxford Instruments | Blue Cryostat| Cryogenic System |   |  | [see Oxford Instruments note](#noteOxfordInstruments)
??? | ??? | Pressure Transducer |  |  | [see Paris-Edinburgh Press note](#notePEPress)
??? | ??? | Helium Level Meter |  |  | [see He Level Meter note](#noteHeLM)
??? | ??? | Magnet| | | [see Magnets note](#noteMagnets)
xxxx | xxxxxxxxxxx | xxxxxxx | xxxxxxxxxxxxx | #NNNN | [see XXXX note](#noteXXXX)

<a name="noteDAE"></a>
##### Note: DAE #####
Main Detector banks + 2-3 monitors.

<a name="noteGalil"></a>
##### Note: Galil #####
HRPD might not actually use any Galils at the present time.  It may use a different type of motor. 

<a name="noteJaws"></a>
##### Note: Jaws #####
Single 4-blade jaws.  Mounted between guide exit and incident collimation slug – not currently known what types of motor are used to drive these. 

<a name="noteIMShutter"></a>
##### Note: Intermediate Shutter #####
HRPD features an "intermediate shutter".  This is hardware controlled and does **NOT** fall within the scope of IBEX (i.e. IBEX will provide no facility to control the intermediate shutter).

<a name="noteMk3Chopper"></a>
##### Note: ISIS Mk3 Choppers #####
HRPD has two ISIS Mk3 choppers.

<a name="notePfeiffer"></a>
##### Note: Pfeiffer #####

1. [Model TPG 26x] (https://www.pfeiffer-vacuum.com/en/products/measurement/activeline/controllers/?detailPdoId=5724), used on the furnace vacuum system 
2. [Model TPG 300](https://www.pfeiffer-vacuum.com/en/products/measurement/modulline/controllers/?detailPdoId=3407), used on the tank/guide vacuum system 

<a name="noteChell"></a>
##### Note: Chell #####
For future experiments requiring pressure transducer (pressure/gas flow data from gas panels). [Chell CCD100](http://www.chell.co.uk/product_details/flow-products/chell-ccd100)

<a name="noteEurotherm"></a>
##### Note: Eurotherm #####
Three Eurotherms in use on HRPD.  Used to control temperature of all top-loading CCR/ He-cryostats and furnaces.

<a name="noteOxfordInstruments"></a>
##### Note: Oxford Instruments #####
Making use of these devices will be a priority for HRPD over the next 12 months (from February 2017 inwards)..

1. Dilution fridge: [models](http://www.isis.stfc.ac.uk/sample-environment/low-temperature/dilution-refrigerators/dilution-refrigerators8825.html) to be determined.
   1. [Kelvinox dilution fridge](http://www.isis.stfc.ac.uk/sample-environment/low-temperature/dilution-refrigerators/kelvinox-dilution-fridge/kelvinox-dilution-fridge13981.html)
2. Blue Cryostat: [models](http://www.isis.stfc.ac.uk/sample-environment/low-temperature/cryostats/cryostats8445.html) to be determined.

<a name="notePEPress"></a>
##### Note: Paris-Edinburgh Press #####
Pressure transducers for supporting use of [Paris-Edinburgh press](http://www.isis.stfc.ac.uk/sample-environment/high-pressure/clamped-cells/paris-edinburgh-cells/paris-edinburgh-cells14179.html) will be required.  HRPD may adopt same or similar configurations to PEARL.

<a name="noteHeLM"></a>
##### Note: He Level Meter #####
May be required in the future.  No further information at present. 

<a name="noteMagnets"></a>
##### Note: Magnets #####
May be required in the future.  No further information at present. 

<a name="noteXXXX"></a>
##### Note: XXXX #####
This is a note. 

## HRPD SECI Configs ##
Document information about HRPD SECI configs here.

## HRPD Genie Scripts ##
Similarly, Document information about HRPD SECI Genie scripts here.

## HRPD Notes ##
Add any notes about special items of equipment, setup or conditions on HRPD that might impact the deployment and configuration of IBEX.
