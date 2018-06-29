This page collects information that will be useful for the implementation of the IBEX control system on INTER.
## Background & Timeline ##
INTER is a high-intensity chemical interfaces reflectometer instrument at ISIS, on TS2. The [INTER](https://www.isis.stfc.ac.uk/Pages/inter.aspx) web page describes the background to the instrument.

## Control System ##
INTER will migrate from the SECI control system to the IBEX control system in MMMMMMMM YYYY.

## INTER Equipment ##
The equipment listed below is used on INTER. Please add new information (e.g. new items of equipment, new notes, information about drivers, etc. to this table).

Manufacturer | Model | Type | Connection | Driver | Notes |
------------ | ------------- | ------------- | ------------- | ------------- | -------------------------------------------
ISIS | DAE 2 | Detector Electronics | Ethernet | | [see DAE note](#noteDAE)
ISIS | Mk3 | Chopper | N/A |     | [see Chopper note](#noteChopper)
GALIL | [DMC2280](http://www.galilmc.com/products/dmc-22x0.php) | Motion Controller | Ethernet | [EPICS](http://www.aps.anl.gov/epics/modules/manufacturer.php#Galil%20Motion%20Control) | | 
??? |  | 4-blade jaws |  |  | [see Jaws note](#noteJaws)
ISIS | ??? | ISIS Vacuum System |  |  |[see Vacuum System note](#noteVacuum)
Pfeiffer | TPG300 | Vacuum Gauge | RS-232 | EPICS | [see Vacuum System note](#noteVacuum)
Eurotherm | Temperature Controller | All models at ISIS | RS-232 | [EPICS](http://www.aps.anl.gov/epics/modules/manufacturer.php#Eurotherm) | [see Eurotherm  note](#noteEurotherm)
Julabo | FP-50 | Water Bath | RS-232 | | [see Water Bath note](#noteWaterBath)
Julabo | FP-52 | Water Bath | RS-232 | | [see Water Bath note](#noteWaterBath)
[KEPCO](http://www.kepcopower.com/bop.htm) | BOP 100-10MG | Bi-Polar Power Supply | RS232 | #187 |[see Kepco note](#noteKepco)
Keithley | 2410 | Source Meter | RS-232 | | [see Keithley note](#noteKeithley)
[Linkam](http://www.linkam.co.uk/) | T95 |  | RS232 |  |[see Linkam note](#noteLinkam)
[Knauer](http://www.knauer.net/) | K6 | Electric valve drive | RS232 |  |[see Knauer note](#noteKnauer)
[Knauer](http://www.knauer.net/) | 1050 | HPLC pump | ??? | | [see Knauer HPLC note](#noteKnauerHPLC)
Hitachi | L-7100 | HPLC pump| ??? | | [see Hitachi note](#noteHitachi)
Nima Trough | ??? | Trough | ??? | | [see Nima Trough note](#noteNimaTrough)
Thurlby | EX355P | PSU | ??? | | [see Thurlby note](#noteThurlby)
Omega | iBTHX | Transmitter | Ethernet | | [see Omega note](#noteOmega)
Watson Marlow | 323 | Syringe Pump | ??? | | [see Syringe Pumps note](#noteSyringePumps)
WPI | Aladdin-1000 | Syringe Pump | ??? | | [see Syringe Pumps note](#noteSyringePumps)
WPI | SP2xx | Syringe Pump | ??? | | [see Syringe Pumps note](#noteSyringePumps)
Weeder | WTDAC-M | Analog Output Card | ??? | | [see Weeder note](#noteWeeder)
ISIS |  | Environment Monitor | ??? | | [see ISIS Environment Monitor note](#noteISISEnvironmentMonitor)

<a name="noteDAE"></a>
##### Note: DAE #####
See multi-detector and single-detector below.

<a name="noteChopper"></a>
##### Note: Choppers #####
INTER has a Mk3 chopper.<br>

<a name="noteJaws"></a>
##### Note: Jaws #####
Provide information about INTER jaws.

<a name="noteVacuum"></a>
##### Note: Vacuum System #####
TPG300 support is implemented via [#216](https://github.com/ISISComputingGroup/IBEX/issues/216) and [#2063](https://github.com/ISISComputingGroup/IBEX/issues/2063)

<a name="noteEurotherm"></a>
##### Note: Eurotherm #####
[Eurotherms](http://www.facilities.rl.ac.uk/isis/computing/ICPdiscussions/INTER/INTER_Eurotherms.jpg) are used to control temperature Orange Cryostat, CCR and Furnace devices.

<a name="noteWaterBath"></a>
##### Note: Water Baths #####
INTER uses Julabo water baths
1. Julabo (which model(s)?)

<a name="noteKEPCO"></a>
##### Note: KEPCO #####
1. [Kepco BOP 100-10MG PSU](http://www.kepcopower.com/bophimod.htm).<br>  See also [#3005](https://github.com/ISISComputingGroup/IBEX/issues/3005)

<a name="noteKeithley"></a>
##### Note: Keithley #####
1. [Keithley 2400 Series Source Meter](https://uk.tek.com/keithley-source-measure-units/keithley-smu-2400-series-sourcemeter).<br>
See also tickets [#1826](https://github.com/ISISComputingGroup/IBEX/issues/1826), [#2695](https://github.com/ISISComputingGroup/IBEX/issues/2695), [#2801](https://github.com/ISISComputingGroup/IBEX/issues/2801) and [#3176](https://github.com/ISISComputingGroup/IBEX/issues/3176).

<a name="noteHitachi"></a>
##### Note: Hitachi #####
Hitachi L-7100 HPLC pump.  Can't find L-7100 on [Hitachi web-site](http://www.hitachi-hightech.com/global/about/corporate/group/hhs (may be obsolete).  Check existing SECI VI for logic and manual.

<a name="noteLinkam"></a>
##### Note: Linkam #####
Location: TBC<br>
There are VIs for this.<br>
See also [Linkam T95 controller](http://www.linkam.co.uk/t95-system-controllers/) and tickets [#1106](https://github.com/ISISComputingGroup/IBEX/issues/1106), [#1496](https://github.com/ISISComputingGroup/IBEX/issues/1496), [#1509](https://github.com/ISISComputingGroup/IBEX/issues/1509).

<a name="noteKnauer"></a>
##### Note: Knauer #####
Knauer K-6 Electric Valve Drive.  [Knauer web site](https://www.knauer.net)<br>
K-6 model appears to have been superseded.  Check existing SECI VI for logic and manual.

<a name="noteKnauerHPLC"></a>
##### Note: Knauer HPLC #####
Knauer HPLC 1050 [Knauer HPLC 1050 is discontinued.](https://www.knauer.net/en/discontinued-smartline-pump-1050-successor-azura-p-61l/p14161).  Check existing SECI VI for logic and manual.

<a name="noteNimaTrough"></a>
##### Note: Nima Trough #####
Nima Trough: SECI used a manufacturer supplied VI.  We may need to do the same in IBEX (via lvDCOM).<br>
**Note:** NIMA Technologies Ltd no longer seem to be in business (their domain name is up for sale).

<a name="noteThurlby"></a>
##### Note: Thurlby #####
Thurlby EX355P PSU - see [#155](https://github.com/ISISComputingGroup/IBEX/issues/155) and [#198](https://github.com/ISISComputingGroup/IBEX/issues/198).

[Thurlby Thandar Instruments EX355P PSU](https://www.aimtti.com/product-category/dc-power-supplies/aim-ex-rseries)

<a name="noteOmega"></a>
##### Note: Omega #####
[OMEGA™ iBTHX transmitter](https://www.omega.co.uk/pptst/IBTX_IBTHX.html) is a device to monitor and record barometric pressure, temperature, relative humidity, and dew point over an Ethernet network or the Internet.

<a name="noteSyringePumps"></a>
##### Note: Syringe Pumps #####
1. [Watson Marlow 323 Syringe Pump](http://www.watson-marlow.com/gb-en/range/watson-marlow/300-tube-pumps/323d/)
1. [WPI Aladdin-1000 Syringe Pump](https://www.wpi-europe.com/products/pumps-and-microinjection/laboratory-syringe-pumps/al1000-220.aspx)
1. [WPI SP2xx Syringe Pump](https://www.wpi-europe.com/products/pumps-and-microinjection/laboratory-syringe-pumps.aspx) - check specific model.

<a name="noteWeeder"></a>
##### Note: Weeder #####
1. [Weeder WTDAC-M](https://weedtech.com/wtdac-m.html) analog output card.

<a name="noteISISEnvironmentMonitor"></a>
##### Note: ISIS Environment Monitor #####
1. The ISIS Environment Monitor is a device to monitor various environmental properties (temperature, pressure, humidity, etc).  There is an existing list of commands and a VI to work from.


ISIS |  | Environment Monitor | ??? | | [see ISIS Environment Monitor note](#noteISISEnvironmentMonitor)



## INTER SECI Configs ##
Document information about INTER SECI configs here.

Configuration Name                     | Sub-Configurations                                 | Last Accessed | Required |
---------------------------------------|----------------------------------------------------|---------------|----------|
INTER_place_holder1.conf             | -                                                  | dd/mm/yyyy    | -        |
INTER_place_holder2.conf             | -                                                  | dd/mm/yyyy    | -        |

## INTER Genie Scripts ##
Similarly, Document information about INTER SECI Genie scripts here.

## INTER Notes ##
INTER has the following specialist panels:
1. INTER Front Panel
1. INTER KEYENCE LK-G
1. INTER Galil DIO
1. INTER High Voltage
1. OFFSPEC Piezo Stage
1. SURF Galil DIO

INTER has the following devices under motion control:
1. FOM
1. Jaws & Height
1. Jaws
1. Laser Gimbal
1. Reflectometer Sample Stack
1. Transmission Monitor
1. INTER Multi Detector
1. INTER Point Detectors
1. INTER Supermirror
