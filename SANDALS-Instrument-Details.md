
This page collects information that will be useful for the implementation of the IBEX control system on SANDALS.
## Background & Timeline ##
SANDALS is a diffractometer instrument at ISIS, on TS1. The [SANDALS](https://www.isis.stfc.ac.uk/Pages/sandals.aspx) web page describes the background to the instrument.

## Control System ##
SANDALS will migrate from the SECI control system to the IBEX control system in January 2018.

## SANDALS Equipment ##
The equipment listed below is used on SANDALS. Please add new information (e.g. new items of equipment, new notes, information about drivers, etc. to this table).

Manufacturer | Model | Type | Connection | Driver | Notes |
------------ | ------------- | ------------- | ------------- | ------------- | -------------------------------------------
ISIS | DAE 2 | Detector Electronics | Ethernet | | [see DAE note](#noteDAE)
ISIS | ??? | Chopper | RS-232 |     | [see Chopper note](#noteChopper)
GALIL | [DMC2280](http://www.galilmc.com/products/dmc-22x0.php) | Motion Controller | Ethernet | [EPICS](http://www.aps.anl.gov/epics/modules/manufacturer.php#Galil%20Motion%20Control) | | 
??? |  | 4-blade jaws |  |  | [see Jaws note](#noteJaws)
ISIS | ??? | ISIS Vacuum System |  |  |[see Vacuum System note](#noteVacuum)
Pfeiffer | TPG300 | Vacuum Gauge | RS-232 | EPICS | [see Vacuum System note](#noteVacuum)
Eurotherm | Temperature Controller | All models at ISIS | RS-232 | [EPICS](http://www.aps.anl.gov/epics/modules/manufacturer.php#Eurotherm) | [see Eurotherm  note](#noteEurotherm)
Oxford Instruments | Orange Cryostat| Cryogenic System |   |  | [see Oxford Instruments note](#noteOxfordInstruments)
Oxford Instruments | Blue Cryostat| Cryogenic System |   |  | [see Oxford Instruments note](#noteOxfordInstruments)
   |   | Closed Cycle Refrigerator | | | | [see CCR note](#noteCCR)
ISIS | Furnace | Furnace |   |  | [see ISIS Furnaces note](#noteISISFurnaces)
ISIS | SANDALS Sample Changer | Sample Changer | RS-232 | | [see SANDALS Sample Changer note](#noteSampleChanger)
Julabo | FP-50 | Water Bath | RS-232 | | [see Water Bath note](#noteWaterBath)
Julabo | FP-52 | Water Bath | RS-232 | | [see Water Bath note](#noteWaterBath)
Haake | ??? | Water Bath | RS-232 | | [see Water Bath note](#noteWaterBath)
Chell | CCD100 | Pressure Transducer | RS-232 | | [see Chell note](#noteChell)
Keithley | 2410 | Source Meter | RS-232 | | [see Keithley note](#noteKeithley)

<a name="noteDAE"></a>
##### Note: DAE #####
Main Detector banks + fixed monitors.

<a name="noteChopper"></a>
##### Note: Choppers #####
N choppers: N-1 double-disk and one T0 chopper.<br>
Choppers are ISIS Mk-X choppers.

<a name="noteJaws"></a>
##### Note: Jaws #####
SANDALS has N four-blade jaws.

<a name="noteVacuum"></a>
##### Note: Vacuum System #####
What level of control/monitoring of the vacuum system does SANDALS need?
TPG300 support is implemented via [#216](https://github.com/ISISComputingGroup/IBEX/issues/216) and [#2063](https://github.com/ISISComputingGroup/IBEX/issues/2063)

<a name="noteEurotherm"></a>
##### Note: Eurotherm #####
Used to control temperature Orange Cryostat, CCR and Furnace devices.

<a name="noteOxfordInstruments"></a>
##### Note: Oxford Instruments #####

1. Orange Cryostat: [models](https://www.isis.stfc.ac.uk/Pages/Low-Temperature-Cryostats.aspx) to be determined.  Orange cryostats are controlled via a temperature controller (e.g. Eurotherm), so nothing on the cryostat itself for IBEX to control.
1. Blue Cryostat: [models](https://www.isis.stfc.ac.uk/Pages/Low-Temperature-Cryostats.aspx) to be determined.
   1. Are these the Heliox and ITC devices?
   1. The Heliox device has a sorption insert (is that relevant to the control system?)
1. Does SANDALS use Dilution fridge?

<a name="noteCCR"></a>
##### Note: Closed Cycle Refrigerators #####
[CCRs](https://www.isis.stfc.ac.uk/Pages/Closed-Cycle-refrigerators,-CCRs.aspx). Not directly computer-controlled  - controlled via Eurotherm.

<a name="noteISISFurnaces"></a>
##### Note: ISIS Furnaces #####
More information on [IRIS Furnaces](https://www.isis.stfc.ac.uk/Pages/High-temperature.aspx).  Furnaces are controlled via a temperature controller (e.g. Eurotherm), so nothing on the furnace itself for IBEX to control.

<a name="noteSampleChanger"></a>
##### Note: SANDALS Sample Changer #####
The SANDALS sample changer can hold up to 15 samples.  It uses a custom controller (i.e. not a Galil).
May need to create a custom stream-driver to handle this device.
NIMROD has the same type of sample changer but, in this case, is controlled by a Galil.

<a name="noteWaterBath"></a>
##### Note: Water Bath #####
SANDALS uses two types of water bath, both Julabo models: FP-50 and FP-52.
See [supported Julabo models](https://github.com/ISISComputingGroup/ibex_developers_manual/wiki/Julabo) for more details.
SANDALS has also used Haake water bath in the past.  Need to check if this is a continuing requirement.

<a name="noteChell"></a>
##### Note: Chell #####
Experiments requiring pressure transducer. [Chell CCD100](http://www.chell.co.uk/product_details/flow-products/chell-ccd100).  See also [#1827](https://github.com/ISISComputingGroup/IBEX/issues/1827).

<a name="noteKeithley"></a>
##### Note: Keithley #####
Experiments requiring source meter. [Keithley 2400 Source Meter](http://uk.tek.com/keithley-source-measure-units/keithley-smu-2400-series-sourcemeter).   See also [#1826](https://github.com/ISISComputingGroup/IBEX/issues/1826).


## SANDALS SECI Configs ##
Document information about SANDALS SECI configs here.

Configuration Name                     | Sub-Configurations                                 | Last Accessed | Required |
---------------------------------------|----------------------------------------------------|---------------|----------|
SANDALS_place_holder1.conf             | -                                                  | dd/mm/yyyy    | -        |
SANDALS_place_holder2.conf             | -                                                  | dd/mm/yyyy    | -        |

## SANDALS Genie Scripts ##
Similarly, Document information about SANDALS SECI Genie scripts here.

## SANDALS Notes ##
Add any notes about special items of equipment, setup or conditions on SANDALS that might impact the deployment and configuration of IBEX.

