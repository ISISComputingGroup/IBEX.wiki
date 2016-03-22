This page collects information that will be useful for the implementation of the new control system on IRIS.
## Background & Timeline ##
IRIS is a long etsablished intrument at ISIS, on TS1. The [IRIS](http://www.isis.stfc.ac.uk/instruments/iris/iris4691.html) web page describes the background to the instrument.  A schematic layout of IRIS is shown in ​[this diagram](http://www.isis.stfc.ac.uk/images/instruments/iris-/iris-schematic4923.jpg).<br>
IRIS shares a port with [OSIRIS](http://www.isis.stfc.ac.uk/instruments/osiris/osiris4667.html). We may need to have a way of sharing information between the IRIS and OSIRIS control systems. It might also be worth migrating IRIS and ​OSIRIS to IBEX at the same time. 

## Control System ##
IRIS will migrate from the SECI control system to the IBEX control system.

## IRIS Equipment ##
The equipment listed below is used on IMAT. Please add new information (e.g. new items of equipment, new notes, information about drivers, etc. to this table).

Manufacturer | Model | Type | Connection | Driver | Notes |
------------ | ------------- | ------------- | ------------- | ------------- | -------------------------------------------
ISIS | DAE 2 | Detector Electronics | Ethernet | | [see DAE note](#noteDAE)
GALIL | [DMC2280](http://www.galilmc.com/products/dmc-22x0.php) | Motion Controller | Ethernet | EPICS | | 
[Pfeiffer](https://www.pfeiffer-vacuum.com/en/products/) | TPG 26x | ISIS Vacuum System | RS232 | | 
[Pfeiffer](https://www.pfeiffer-vacuum.com/en/products/) | TPG 300 | ISIS Vacuum System | RS232 | #216 | 
ISIS | Mk3 Chopper | Chopper | Ethernet/.NET | #169 | 
McLennan | PM600 | Motion Controller | RS-232 | [EPICS](http://www.aps.anl.gov/epics/modules/manufacturer.php#McLennan%20Servo%20Supplies) | [see McLennan note](#noteMcLennan)
Leybold | 1040 100mm TL GM | Top-Loading Closed Cycle Refrigerator | | | [see Leybold note](#noteLeybold )
Sumitomo | 4K 100mm TL GM | Top-Loading Closed Cycle Refrigerator | | | [see Sumitomo note](#noteSumitomo)
Oxford Instruments | Dilution Fridge | Cryogenic System | RS-232 | | [see Oxford Instruments note](#noteOxfordInstruments)
Oxford Instruments | Blue Cryostat| Cryogenic System | RS-232 | | [see Oxford Instruments note](#noteOxfordInstruments)
ILL?|  | Orange Cryostat | Cryogenic System | RS-232 | | [see Orange Cryostat note](#noteOrangeCryostat)
ISIS | Furnace | High temperature furnace | RS-232 | | [see Furnace note](#noteFurnace)
Eurotherm | Temperature Controller| All models at ISIS | RS-232 | EPICS | [see Eurotherm  note](#noteEurotherm )
[CNR](http://tom.its.me.cnr.it/~aliotta/index.html) | Camera2 | | | | [see Messina Camera note](#noteMessinaCamera)
[CNR](http://tom.its.me.cnr.it/~aliotta/index.html) | Camera Focussing | | | | [see Messina Camera note](#noteMessinaCamera)
Newport | [M-ILS50PP](http://search.newport.com/?q=*&x2=sku&q2=M-ILS50PP) | Linear Stage, Stepper Motor | Ethernet | EPICS | [see Newport Motor note](#noteNewportMotor)

<a name="noteDAE"></a>
##### Note: DAE #####
Main Detector banks + 2-3 monitors.

<a name="noteMcLennan"></a>
##### Note: McLennan #####
Controls Rotating centre-stick, McLennan-Newport Rotation Stage 

<a name="noteLeybold"></a>
##### Note: Leybold #####
[CCR-11](http://www.isis.stfc.ac.uk/sample-environment/low-temperature/ccrs/ccr-parameters---pdf9787.pdf). Not directly computer-controlled 

<a name="noteSumitomo"></a>
##### Note: Sumitomo #####
[CCR-64](http://www.isis.stfc.ac.uk/sample-environment/low-temperature/ccrs/ccr-parameters---pdf9787.pdf). Not directly computer-controlled 

<a name="noteOxfordInstruments"></a>
##### Note: Oxford Instruments #####

1. Dilution fridge: [models](http://www.isis.stfc.ac.uk/sample-environment/low-temperature/dilution-refrigerators/dilution-refrigerators8825.html) to be determined.
2. Blue Cryostat: [models](http://www.isis.stfc.ac.uk/sample-environment/low-temperature/cryostats/cryostats8445.html) to be determined.

<a name="noteOrangeCryostat"></a>
##### Note: Orange Cryostat #####
Orange Cryostat: [models](http://www.isis.stfc.ac.uk/sample-environment/low-temperature/cryostats/cryostats8445.html) to be determined.  Eurotherm controlled.

<a name="noteEurotherm"></a>
##### Note: Eurotherm #####
Used to control temperature of Be Filter, Furnace, Orange Cryostat devices.
