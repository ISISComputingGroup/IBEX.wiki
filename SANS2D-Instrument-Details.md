This page collects information that will be useful for the implementation of the IBEX control system on SANS2D.
## Background & Timeline ##
SANS2D is a Time-of-Flight Small-Angle Neutron Scattering instrument, on TS2. The [SANS2D](https://www.isis.stfc.ac.uk/Pages/SANS2D.aspx) web page describes the background to the instrument.

## Mini-IBEX on SANS2D ##
This section contains relating to the mini-IBEX server on SANS2D.  This information can be deleted once SANS2D has migrated to a full IBEX server.

SANS2D is a SECI instrument, but uses the IBEX interactions for dealing with the CAEN HV.
As such, it has some setup which is not automated, but is needed to function correctly.

If NDXSANS2D is restarted, then, you will need to run start_inst (the version of IBEX is still currently that old, as the CAEN hasn't changed in that time). This should run the reduced version of the start_inst code, but it does kill SECI as well as everything else. After this SECI can be restarted.

If the HVCAEN_01 IOC doesn't automatically start, then either use the console to connect and start the IOC, or use the reset comms button on the CAEN VI which will start the IOC via the console in the background.

## Control System ##
SANS2D will migrate from the SECI control system to the IBEX control system in MMMMMMMM YYYY.

## SANS2D Equipment ##
The equipment listed below is used on SANS2D. Please add new information (e.g. new items of equipment, new notes, information about drivers, etc. to this table).

Manufacturer | Model | Type | Connection | Driver | Notes |
------------ | ------------- | ------------- | ------------- | ------------- | -------------------------------------------
ISIS | DAE 2 | Detector Electronics | Ethernet | | [see DAE note](#noteDAE)
ISIS | Mk3 | Chopper | N/A |     | [see Chopper note](#noteChopper)
GALIL | [DMC2280](http://www.galilmc.com/products/dmc-22x0.php) | Motion Controller | Ethernet | [EPICS](http://www.aps.anl.gov/epics/modules/manufacturer.php#Galil%20Motion%20Control) | | 
Huber|  | Sample Stack | Ethernet |  |  | [see Huber note](#noteHuber)
McLennan | PM600 | Motion Controller | RS-232 | [EPICS] | [see McLennan note](#noteMcLennan)
Newport | SMC100 | Motion Controller | RS-232 | [EPICS] | [see Newport note](#noteNewport)
??? |  | 4-blade jaws |  |  | [see Jaws note](#noteJaws)
ISIS | ??? | ISIS Vacuum System |  |  |[see Vacuum System note](#noteVacuum)
Pfeiffer | TPG300 | Vacuum Gauge | RS-232 | EPICS | [see Vacuum System note](#noteVacuum)
Eurotherm | Temperature Controller | All models at ISIS | RS-232 | [EPICS](http://www.aps.anl.gov/epics/modules/manufacturer.php#Eurotherm) | [see Eurotherm  note](#noteEurotherm)
Julabo | FP-50 | Water Bath | RS-232 | | [see Julabo note](#noteJulabo)
Julabo | FP-52 | Water Bath | RS-232 | | [see Julabo note](#noteJulabo)
[Knauer](http://www.knauer.net/) | K6 | Electric valve drive | RS232 |  |[see Knauer note](#noteKnauer)
[Knauer](http://www.knauer.net/) | 1050 | HPLC pump | ??? | | [see Knauer HPLC note](#noteKnauerHPLC)
Hitachi | L-7100 | HPLC pump| ??? | | [see Hitachi note](#noteHitachi)
[KEPCO](http://www.kepcopower.com/bop.htm) | BOP 100-10MG | Bi-Polar Power Supply | RS232 | #187 |[see Kepco note](#noteKepco)
[KEPCO](http://www.kepcopower.com/bop.htm) | BIT 4886 | I/F card | GPIB, RS-232 |  |[see Kepco note](#noteKepco)
Thurlby | EX355P | PSU | ??? | | [see Thurlby note](#noteThurlby)
Keithley | 2400 | Source Meter | RS-232 | #1826 | [see Keithley note](#noteKeithley)
Neocera | LTC-21 | Temperature Controller | RS-232 | | [see Neocera note](#noteNeocera)
[Linkam](http://www.linkam.co.uk/) | T95 |  | RS232 |  |[see Linkam note](#noteLinkam)
Oxford Instruments | Triton | Dilution Fridge | RS-232 | | [see Oxford Instruments note](#noteOxfordInstruments)
Oxford Instruments | Mercury | Temperature Controller | RS-232 | | [see Oxford Instruments note](#noteOxfordInstruments)
Oxford Instruments |  | Cryogenic Equipment | RS-232 | | [see Oxford Instruments note](#noteOxfordInstruments)
Birmingham | 17T Magnet | Super conducting magnet | RS-232 |  | see Birmingham Magnet note](#noteBirmMag)
Omega | iBTHX | Transmitter | Ethernet | | [see Omega note](#noteOmega)
ORDELA | 2100N | Ordela Detector |  | | [see Ordela Detector note](#noteOrdelaDetector)
ISIS | LOQ | Couette Cell |  | | [see Couette Cell note](#noteCouetteCell)
ISIS | LOQ | T-Jump Cell |  | | [see T-Jump Cell note](#noteTJumpCell)
WPI | Aladdin-1000 | Syringe Pump | ??? | | [see Syringe Pumps note](#noteSyringePumps)


<a name="noteDAE"></a>
##### Note: DAE #####
See multi-detector and single-detector below.

<a name="noteChopper"></a>
##### Note: Choppers #####
SANS2D has a Mk3 chopper.<br>

<a name="noteJaws"></a>
##### Note: Jaws #####
Provide information about SANS2D jaws.

<a name="noteHuber"></a>
##### Note: Huber #####
1. [Huber](http://www.xhuber.de/en/home/).
1. According to Huber's web-site, a Huber SMC9000 is a motion controller.  See [SMC 9300](http://www.xhuber.de/en/product-groups/3-control-systems/smc-9300/) which appears to be the latest of the 9000-series and [SMC 9000](http://www.xhuber.de/fileadmin/user_upload/downloads/usermanuals/9000_1103.pdf)
   * However, in terms of SANS2D, Huber seems to refer to a sample stack.  Need to get to the bottom of this confusion.  I guess it is a Huber sample stack (how many axes?) controlled by a SMC 9000 controller.

<a name="noteMcLennan"></a>
##### Note: McLennan #####
Support for McLennan devices is well established (see [#1099](https://github.com/ISISComputingGroup/IBEX/issues/1099) and [#1100](https://github.com/ISISComputingGroup/IBEX/issues/1100) and subsequent tickets.

<a name="noteNewport"></a>
##### Note: Newport #####
1. [Newport SMC100](https://www.newport.com/f/smc100-single-axis-dc-or-stepper-motion-controller)
1. EPICS drivers for [Newport devices](https://epics.anl.gov/modules/manufacturer.php#Newport)
1. See also [#824](https://github.com/ISISComputingGroup/IBEX/issues/824)

<a name="noteVacuum"></a>
##### Note: Vacuum System #####
TPG300 support is implemented via [#216](https://github.com/ISISComputingGroup/IBEX/issues/216) and [#2063](https://github.com/ISISComputingGroup/IBEX/issues/2063)

<a name="noteEurotherm"></a>
##### Note: Eurotherm #####
[Eurotherms](http://www.facilities.rl.ac.uk/isis/computing/ICPdiscussions/SANS2D/SANS2D_Eurotherms.jpg) are used to control temperature Orange Cryostat, CCR and Furnace devices.

<a name="noteJulabo"></a>
##### Note: Julabo #####
SANS2D uses Julabo water baths
1. Julabo Water Bath (which models?)

<a name="noteKepco"></a>
##### Note: KEPCO #####
1. [Kepco BOP 100-10MG PSU](http://www.kepcopower.com/bophimod.htm).<br>  See also [#3005](https://github.com/ISISComputingGroup/IBEX/issues/3005)
1. [Kepco BIT 4886](http://www.kepcopower.com/bit.htm) is an interface card for Kepco bi-polar ([BOP](http://www.kepcopower.com/bop.htm)) power supplies.

<a name="noteThurlby"></a>
##### Note: Thurlby #####
[Thurlby Thandar Instruments](https://www.aimtti.com/)
1. [Thurlby Thandar Instruments EX355P PSU](https://www.aimtti.com/product-category/dc-power-supplies/aim-ex-rseries)
   * see [#155](https://github.com/ISISComputingGroup/IBEX/issues/155) and [#198](https://github.com/ISISComputingGroup/IBEX/issues/198).

<a name="noteHitachi"></a>
##### Note: Hitachi #####
Hitachi L-7100 HPLC pump.  Can't find L-7100 on [Hitachi web-site](http://www.hitachi-hightech.com/global/about/corporate/group/hhs (may be obsolete).  Check existing SECI VI for logic and manual.

<a name="noteKnauer"></a>
##### Note: Knauer #####
1. Knauer K-6 Electric Valve Drive.  [Knauer web site](https://www.knauer.net)<br>
   * K-6 model appears to have been superseded.  Check existing SECI VI for logic and manual.

<a name="noteKnauerHPLC"></a>
##### Note: Knauer HPLC #####
Knauer HPLC 1050 [Knauer HPLC 1050 is discontinued.](https://www.knauer.net/en/discontinued-smartline-pump-1050-successor-azura-p-61l/p14161).  Check existing SECI VI for logic and manual.

<a name="noteKeithley"></a>
##### Note: Keithley #####
1. [Keithley 2400 Source Meter](http://uk.tek.com/keithley-source-measure-units/keithley-smu-2400-series-sourcemeter)
1. See also [#1826](https://github.com/ISISComputingGroup/IBEX/issues/1826), [#3176](https://github.com/ISISComputingGroup/IBEX/issues/3176)

<a name="noteNeocera"></a>
##### Note: Neocera #####
Low temperature experiments?[Neocera LTC-21 Manual](http://www.learningace.com/doc/1930968/c158a999ade262112ff5748f23dbcb60/ltc-21-manual)

<a name="noteLinkam"></a>
##### Note: Linkam #####
There are VIs for this.<br>
See also [Linkam T95 controller](http://www.linkam.co.uk/t95-system-controllers/) and tickets [#1106](https://github.com/ISISComputingGroup/IBEX/issues/1106), [#1496](https://github.com/ISISComputingGroup/IBEX/issues/1496), [#1509](https://github.com/ISISComputingGroup/IBEX/issues/1509).

<a name="noteOxfordInstruments"></a>
##### Note: Oxford Instruments #####

1. Support for OI ITC503 created as part of [#2593](https://github.com/ISISComputingGroup/IBEX/issues/2593)
1. Support for Mercury Temperature Controller was created as part of [#2840](https://github.com/ISISComputingGroup/IBEX/issues/2840)
1. Dilution fridge: [models](https://www.isis.stfc.ac.uk/Pages/Dilution-Refrigerators.aspx) to be determined.
   * Triton LabVIEW Driver : C:\LabVIEW Modules\Drivers\Triton
   * Triton Documentation : C:\LabVIEW Modules\Drivers\Triton\Documentation
   * See also [#2915](https://github.com/ISISComputingGroup/IBEX/issues/2915)

<a name="noteBirmMag"></a>
##### Note: Birmingham Magnet #####
1. Is the Birmingham 17T Magnet the same as the [Scientific Magnetics](http://www.scientificmagnetics.co.uk/) 17T Magnet?

<a name="noteOmega"></a>
##### Note: Omega #####
[OMEGA™ iBTHX transmitter](https://www.omega.co.uk/pptst/IBTX_IBTHX.html) is a device to monitor and record barometric pressure, temperature, relative humidity, and dew point over an Ethernet network or the LOQnet.

<a name="noteOrdelaDetector"></a>
##### Note: Ordela Detector #####
1. [ORDELA](http://www.ordela.com/) (Oak Ridge Detector Laboratory) is a manufacturer of area-detector devices.  It is a spin-off from Oak Ridge National Laboratory.
1. Is this the same type of detector as LOQ?
   * On LOQ: data is acquired from the Ordela Detector by an [NI FieldPoint](http://sine.ni.com/nips/cds/view/p/lang/en/nid/1206) device.

<a name="noteCouetteCell"></a>
##### Note: Couette Cell #####
1.  The Couette Cell is driven by a [McLennan PM1000](#noteMcLennan) (compatible with a PM600).
1. See also [#3105](https://github.com/ISISComputingGroup/IBEX/issues/3105)

<a name="noteTJumpCell"></a>
##### Note: T-Jump Cell #####
1. The T-Jump Cell is driven by a Keithley 2400.
1. See also [#3175](https://github.com/ISISComputingGroup/IBEX/issues/3175)

<a name="noteSyringePumps"></a>
##### Note: Syringe Pumps #####
1. [WPI Aladdin-1000 Syringe Pump](https://www.wpi-europe.com/products/pumps-and-microinjection/laboratory-syringe-pumps/al1000-220.aspx)

## SANS2D Notes ##
SANS2D has the following specialist panels/systems:
1. SANS2D CAEN
1. SANS2D Detector Temperature
1. SANS2D DLS
1. LOQ Couette Cell
1. LOQ T-Jump Cell
1. SANS2D Tank
1. SANS2D Waveguide
1. SANS2D Vacuum System

SANS2D has the following devices under motion control:
1. goniometer
1. jaws
1. rotation stage
1. sample changer 2-axis
1. sample changer
1. stirring stages
   * See also [ControlsWork #553](https://github.com/ISISComputingGroup/ControlsWork/issues/553)
1. XYZ stage
1. SANS2D has a "Baldor drive".  Find out what this is.  Does it need to be controlled? <br>
   * See also [ControlsWork #62](https://github.com/ISISComputingGroup/ControlsWork/issues/62) and [ControlsWork #554](https://github.com/ISISComputingGroup/ControlsWork/issues/554)


## SANS2D SECI Configs ##
Document information about SANS2D SECI configs here.

Configuration Name                     | Sub-Configurations                                 | Last Accessed | Required |
---------------------------------------|----------------------------------------------------|---------------|----------|
SANS2D_place_holder1.conf              | -                                                  | dd/mm/yyyy    | -        |
SANS2D_place_holder2.conf              | -                                                  | dd/mm/yyyy    | -        |

## SANS2D Genie Scripts ##
Similarly, Document information about SANS2D SECI Genie scripts here.

## SANS2D Baldor Drives ##
SANS2D has 5 guides on the front end. Each of these has a significant weight - ~3 tonnes. The motors used to lift the guides are servo motors.  Galil controllers cannot provide sufficient power to motors capable of lifting such weights.  As a result, some Baldor drives were introduced to provide the power required to lift these guides. They are digital motion controllers that can communicate with a control system and have settings in each controller to drive the motor.

However, ISIS uses them as pseudo dumb power amplifiers only. A Galil drives the axes like a servo - it provides an analogue signal to the Baldor to ask it to drive, but no core power. The Baldor drives the axes.  Therefore, from the point of view of SECI or IBEX, the Baldor drives appear as Galil axes. 

The Baldor drives do need to be set up – but this is done independently. Historically, this entire arrangement caused a lot of problems during commissioning.  There is a bespoke homing routine in use with this setup (the need for such a thing has been questioned but, for now, a bespoke homing routine continues in use).

**Important Note:** These are the only Baldor axes at ISIS.  There is limited support (apparently Baldor has been bought out since SANS2D was commissioned). For SANS2D to operate, the axes must be operational.  The motion control group are considering whether to convert these axes to a Beckoff system that is supportable.  At the present time (November 2018) no decision has been taken to replace the Baldor drives.  However, people are aware that support for these is limited.
