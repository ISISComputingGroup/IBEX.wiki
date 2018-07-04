This page collects information that will be useful for the implementation of the IBEX control system on LOQ.
## Background & Timeline ##
LOQ is a time-of-flight SANS instrument instrument at ISIS, on TS1. The [LOQ](https://www.isis.stfc.ac.uk/Pages/LOQ.aspx) web page describes the background to the instrument.

## Control System ##
LOQ will migrate from the SECI control system to the IBEX control system in MMMMMMMM YYYY.

## LOQ Equipment ##
The equipment listed below is used on LOQ. Please add new information (e.g. new items of equipment, new notes, information about drivers, etc. to this table).

Manufacturer | Model | Type | Connection | Driver | Notes |
------------ | ------------- | ------------- | ------------- | ------------- | -------------------------------------------
ISIS | DAE 2 | Detector Electronics | Ethernet | | [see DAE note](#noteDAE)
ISIS | Mk3 | Chopper | N/A |     | [see Chopper note](#noteChopper)
GALIL | [DMC2280](http://www.galilmc.com/products/dmc-22x0.php) | Motion Controller | Ethernet | [EPICS]
Huber| SMC 9000 | Motion Controller | Ethernet |  |  | [see Huber note](#noteHuber)
McLennan | PM600 | Motion Controller | RS-232 | [EPICS](http://www.aps.anl.gov/epics/modules/manufacturer.php#McLennan%20Servo%20Supplies) | [see McLennan note](#noteMcLennan)
??? |  | 4-blade jaws |  |  | [see Jaws note](#noteJaws)
ISIS | ??? | ISIS Vacuum System |  |  |[see Vacuum System note](#noteVacuum)
Pfeiffer | TPG300 | Vacuum Gauge | RS-232 | EPICS | [see Vacuum System note](#noteVacuum)
Eurotherm | Temperature Controller | All models at ISIS | RS-232 | [EPICS](http://www.aps.anl.gov/epics/modules/manufacturer.php#Eurotherm) | [see Eurotherm  note](#noteEurotherm)
Julabo | FP-50 | Water Bath | RS-232 | | [see Water Bath note](#noteWaterBath)
Julabo | FP-52 | Water Bath | RS-232 | | [see Water Bath note](#noteWaterBath)
ISIS |  | Julabo Valve |  | | [see Water Bath note](#noteWaterBath)
Danfysik | 8000 | PSU | RS232 | DFKPS | [see Danfysik note](#noteDanfysik) 
Thurlby | EX355P | PSU | ??? | | [see Thurlby note](#noteThurlby)
Keithley | 2400 | Source Meter | RS-232 | #1826 | [see Keithley note](#noteKeithley)
Omega | iBTHX | Transmitter | Ethernet | | [see Omega note](#noteOmega)
ISIS | LOQ | Couette Cell |  | | [see Couette Cell note](#noteCouetteCell)
ORDELA |  | Ordela Detector |  | | [see Ordela Detector note](#noteOrdelaDetector)
ISIS | LOQ | Sample Changer Scan |  | | [see Sample Changer note](#noteSampleChanger)
ISIS | LOQ | T-Jump Cell |  | | [see T-Jump Cell note](#noteTJumpCell)


<a name="noteDAE"></a>
##### Note: DAE #####
See multi-detector and single-detector below.

<a name="noteChopper"></a>
##### Note: Choppers #####
LOQ has an ISIS Mk3 chopper.<br>

<a name="noteJaws"></a>
##### Note: Jaws #####
Provide information about LOQ jaws.

<a name="noteHuber"></a>
##### Note: Huber #####
1. [Huber](http://www.xhuber.de/en/home/).
1. According to Huber's web-site, a Huber SMC9000 is a motion controller.  See [SMC 9300](http://www.xhuber.de/en/product-groups/3-control-systems/smc-9300/) which appears to be the latest of the 9000-series and [SMC 9000](http://www.xhuber.de/fileadmin/user_upload/downloads/usermanuals/9000_1103.pdf)
   * However, in terms of LOQ, Huber seems to refer to a sample stack.  Need to get to the bottom of this confusion.  I guess it is a Huber sample stack (how many axes?) controlled by a SMC 9000 controller.

<a name="noteMcLennan"></a>
##### Note: McLennan #####
Support for McLennan devices is well established (see [#1099](https://github.com/ISISComputingGroup/IBEX/issues/1099) and [#1100](https://github.com/ISISComputingGroup/IBEX/issues/1100) and subsequent tickets.

<a name="noteVacuum"></a>
##### Note: Vacuum System #####
TPG300 support is implemented via [#216](https://github.com/ISISComputingGroup/IBEX/issues/216) and [#2063](https://github.com/ISISComputingGroup/IBEX/issues/2063)

<a name="noteEurotherm"></a>
##### Note: Eurotherm #####
[Eurotherms](http://www.facilities.rl.ac.uk/isis/computing/ICPdiscussions/LOQ/LOQ_Eurotherms.jpg) are used to control temperature Orange Cryostat, CCR and Furnace devices.

<a name="noteWaterBath"></a>
##### Note: Water Baths #####
LOQ uses Julabo water baths
1. Julabo (which model(s)?)
1. Does the Julabo valve need controlling (if so, how is this done?)

<a name="noteDanfysik"></a>
##### Note: Danfysik #####
1. [Danfysik Power Supplies](http://www.danfysik.com/en/products/power-supplies/): model 8000 appears to have been superseded by model 8500.
1. [User and Software Manuals](http://www.facilities.rl.ac.uk/isis/computing/ICPdiscussions/Forms/AllItems.aspx?RootFolder=%2Fisis%2Fcomputing%2FICPdiscussions%2FPower%20Supplies&FolderCTID=0x01200027AD8F05966A2748B3B04C98BB5B442B&View={F2C33C51-70E6-4343-B937-2C59A2568306}&InitialTabId=Ribbon%2EDocument&VisibilityContext=WSSTabPersistence) for System 8500.
1. See [#1208](https://github.com/ISISComputingGroup/IBEX/issues/1208) for comms settings.

<a name="noteThurlby"></a>
##### Note: Thurlby #####
Thurlby EX355P PSU - see [#155](https://github.com/ISISComputingGroup/IBEX/issues/155) and [#198](https://github.com/ISISComputingGroup/IBEX/issues/198).

[Thurlby Thandar Instruments EX355P PSU](https://www.aimtti.com/product-category/dc-power-supplies/aim-ex-rseries)

<a name="noteKeithley"></a>
##### Note: Keithley #####
1. [Keithley 2400 Source Meter](http://uk.tek.com/keithley-source-measure-units/keithley-smu-2400-series-sourcemeter)
1. See also [#1826](https://github.com/ISISComputingGroup/IBEX/issues/1826), [#3176](https://github.com/ISISComputingGroup/IBEX/issues/3176)

<a name="noteOmega"></a>
##### Note: Omega #####
[OMEGA™ iBTHX transmitter](https://www.omega.co.uk/pptst/IBTX_IBTHX.html) is a device to monitor and record barometric pressure, temperature, relative humidity, and dew point over an Ethernet network or the LOQnet.

<a name="noteCouetteCell"></a>
##### Note: Couette Cell #####
1.  The Couette Cell is driven by a [McLennan PM1000](#noteMcLennan) (compatible with a PM600).
1. See also [#3105](https://github.com/ISISComputingGroup/IBEX/issues/3105)

<a name="noteOrdelaDetector"></a>
##### Note: Ordela Detector #####
1. [ORDELA](http://www.ordela.com/) (Oak Ridge Detector Laboratory) is a manufacturer of area-detector devices.  It is a spin-off from Oak Ridge National Laboratory.
1. Data is acquired from the Ordela Detector by an [NI FieldPoint](http://sine.ni.com/nips/cds/view/p/lang/en/nid/1206) device.

<a name="noteSampleChanger"></a>
##### Note: Sample Changer #####
1. The LOQ Sample Changer is driven by a Galil(?).
1. What is the LOQ Sample Changer Scan (a special VI?)

<a name="noteTJumpCell"></a>
##### Note: T-Jump Cell #####
1. The T-Jump Cell is driven by a Keithley 2400.
1. See also [#3175](https://github.com/ISISComputingGroup/IBEX/issues/3175)

## LOQ Notes ##
LOQ has the following specialist panels:
1. <None>

LOQ has the following devices under motion control:
1. sample changer (2-axis)
1. transmission monitor

## LOQ SECI Configs ##
Document information about LOQ SECI configs here.

Configuration Name                     | Sub-Configurations                                 | Last Accessed | Required |
---------------------------------------|----------------------------------------------------|---------------|----------|
LOQ_place_holder1.conf                 | -                                                  | dd/mm/yyyy    | -        |
LOQ_place_holder2.conf                 | -                                                  | dd/mm/yyyy    | -        |

## LOQ Genie Scripts ##
Similarly, Document information about LOQ SECI Genie scripts here.

