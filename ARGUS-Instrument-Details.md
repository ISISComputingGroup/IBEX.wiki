This page collects information that will be useful for the implementation of the IBEX control system on ARGUS.
## Background & Timeline ##
ARGUS is a general purpose muon spectrometer at ISIS, on TS1. The [ARGUS](https://www.isis.stfc.ac.uk/Pages/argus.aspx) web page describes the background to the instrument.

## Control System ##
ARGUS will migrate from the SECI control system to the IBEX control system in MMMMMMMM YYYY.

## ARGUS Equipment ##
The equipment listed below is used on ARGUS. Please add new information (e.g. new items of equipment, new notes, information about drivers, etc. to this table).

Manufacturer | Model | Type | Connection | Driver | Notes |
------------ | ------------- | ------------- | ------------- | ------------- | -------------------------------------------
ISIS | DAE 2 | Detector Electronics | Ethernet | | [see DAE note](#noteDAE)
ISIS | Mk3 | Chopper | N/A |     | [see Chopper note](#noteChopper)
GALIL | [DMC2280](http://www.galilmc.com/products/dmc-22x0.php) | Motion Controller | Ethernet | [EPICS](http://www.aps.anl.gov/epics/modules/manufacturer.php#Galil%20Motion%20Control) | | 
McLennan | PM600 | Motion Controller | RS-232 | [EPICS](http://www.aps.anl.gov/epics/modules/manufacturer.php#McLennan%20Servo%20Supplies) | [see McLennan note](#noteMcLennan)
??? |  | 4-blade jaws |  |  | [see Jaws note](#noteJaws)
ISIS | ??? | ISIS Vacuum System |  |  |[see Vacuum System note](#noteVacuum)
Pfeiffer | TPG300 | Vacuum Gauge | RS-232 | EPICS | [see Vacuum System note](#noteVacuum)
Eurotherm | Temperature Controller | All models at ISIS | RS-232 | [EPICS](http://www.aps.anl.gov/epics/modules/manufacturer.php#Eurotherm) | [see Eurotherm  note](#noteEurotherm)
Aeroflex/IFR | 2030 | Signal Generator | RS-232 | | [see Aeroflex note](#note-Aeroflex)
Julabo | FP-50 | Water Bath | RS-232 | | [see Water Bath note](#noteWaterBath)
Julabo | FP-52 | Water Bath | RS-232 | | [see Water Bath note](#noteWaterBath)
[KEPCO](http://www.kepcopower.com/bop.htm) | BOP 100-10MG | Bi-Polar Power Supply | RS232 | #187 |[see Kepco note](#noteKepco)
Kepco | BIT 4886 | I/F card | GPIB, RS-232 | | [see Kepco note](#noteKepco)
Thurlby | EX355P | PSU | ??? | | [see Thurlby note](#noteThurlby)
Danfysik | 8000 | PSU | RS232 | DFKPS | [see Danfysik note](#noteDanfysik) |
TDK | Lambda Genesys | PSU | RS232 | TDK_ LAMBDA_ GENESYS | [see Genesys note](#noteGenesys) |
LakeShore | 332 | Temperature Controller | RS-232 | [EPICS](http://www.aps.anl.gov/epics/modules/manufacturer.php#Lakeshore) | [see LakeShore note](#noteLakeshore )
LakeShore | 460 | Gaussmeter | RS-232 | [EPICS](http://www.aps.anl.gov/epics/modules/manufacturer.php#Lakeshore) | [see LakeShore note](#noteLakeshore )
Neocera | LTC-21 | Temperature Controller | RS-232 | | [see Neocera note](#noteNeocera)
ICE |  | Oxford ICE Cube | ??? | | [see Oxford ICE Cube note](#note-Oxford-ICE-Cube)
[CAEN](http://www.caen.it/csite/HomePage.jsp) | V895 | Discriminator | ??? | |[see CAEN note](#noteCAEN)
Oxford Instruments | Triton | Dilution Fridge | RS-232 | | [see Oxford Instruments note](#noteOxfordInstruments)
Oxford Instruments | Mercury | Temperature Controller | RS-232 | | [see Oxford Instruments note](#noteOxfordInstruments)
Oxford Instruments |  | Cryogenic Equipment | RS-232 | | [see Oxford Instruments note](#noteOxfordInstruments)
Cryomagnetics | LM500| Liquid Cryogen Level Monitor | RS-232 | | [see Cryomagnetics note](#noteCryomagnetics)


<a name="noteDAE"></a>
##### Note: DAE #####
See multi-detector and single-detector below.

<a name="noteChopper"></a>
##### Note: Choppers #####
ARGUS has a Mk3 chopper.<br>

<a name="noteJaws"></a>
##### Note: Jaws #####
Provide information about ARGUS jaws.

<a name="noteMcLennan"></a>
##### Note: McLennan #####
Support for McLennan devices is well established (see [#1099](https://github.com/ISISComputingGroup/IBEX/issues/1099) and [#1100](https://github.com/ISISComputingGroup/IBEX/issues/1100) and subsequent tickets.

<a name="noteVacuum"></a>
##### Note: Vacuum System #####
TPG300 support is implemented via [#216](https://github.com/ISISComputingGroup/IBEX/issues/216) and [#2063](https://github.com/ISISComputingGroup/IBEX/issues/2063)

<a name="noteEurotherm"></a>
##### Note: Eurotherm #####
[Eurotherms](http://www.facilities.rl.ac.uk/isis/computing/ICPdiscussions/ARGUS/ARGUS_Eurotherms.jpg) are used to control temperature Orange Cryostat, CCR and Furnace devices.

<a name="note-Aeroflex"></a>
##### Note: Aeroflex/IFR #####
Aeroflex has been through a complicated series of sales in recent years.  The [Aeroflex manuals](https://avcomm.viavisolutions.com/component/edocman/2030-manuals) are probably a good place to start, along with any existing VIs.  See also [IFR 2023A](https://www.atecorp.com/products/ifr/2023a)

<a name="noteWaterBath"></a>
##### Note: Water Baths #####
ARGUS uses Julabo water baths
1. Julabo (which model(s)?)

<a name="noteKepco"></a>
##### Note: Kepco System #####
1. [Kepco BIT 4886](http://www.kepcopower.com/bit.htm) is an interface card for Kepco bi-polar ([BOP](http://www.kepcopower.com/bop.htm)) power supplies.
1. [Kepco BOP 100-10MG PSU](http://www.kepcopower.com/bophimod.htm).<br>  See also [#3005](https://github.com/ISISComputingGroup/IBEX/issues/3005)

<a name="noteThurlby"></a>
##### Note: Thurlby #####
Thurlby EX355P PSU - see [#155](https://github.com/ISISComputingGroup/IBEX/issues/155) and [#198](https://github.com/ISISComputingGroup/IBEX/issues/198).

[Thurlby Thandar Instruments EX355P PSU](https://www.aimtti.com/product-category/dc-power-supplies/aim-ex-rseries)

<a name="noteDanfysik"></a>
##### Note: Danfysik #####
1. [Danfysik Power Supplies](http://www.danfysik.com/en/products/power-supplies/): model 8000 appears to have been superseded by model 8500.
1. [User and Software Manuals](http://www.facilities.rl.ac.uk/isis/computing/ICPdiscussions/Forms/AllItems.aspx?RootFolder=%2Fisis%2Fcomputing%2FICPdiscussions%2FPower%20Supplies&FolderCTID=0x01200027AD8F05966A2748B3B04C98BB5B442B&View={F2C33C51-70E6-4343-B937-2C59A2568306}&InitialTabId=Ribbon%2EDocument&VisibilityContext=WSSTabPersistence) for System 8500.
1. See [#1208](https://github.com/ISISComputingGroup/IBEX/issues/1208) for comms settings.

<a name="noteGenesys"></a>
##### Note: TDK Lambda Genesys #####
1. [TDK Lambda Genesys Power Supplies](https://uk.tdk-lambda.com/products/programmable-power-supplies/).
1. [Safety, User and Programming Manuals](http://www.facilities.rl.ac.uk/isis/computing/ICPdiscussions/Forms/AllItems.aspx?RootFolder=%2Fisis%2Fcomputing%2FICPdiscussions%2FPower%20Supplies&FolderCTID=0x01200027AD8F05966A2748B3B04C98BB5B442B&View={F2C33C51-70E6-4343-B937-2C59A2568306}&InitialTabId=Ribbon%2EDocument&VisibilityContext=WSSTabPersistence) for System 8500.
1. See also [#983](https://github.com/ISISComputingGroup/IBEX/issues/983), [#2276](https://github.com/ISISComputingGroup/IBEX/issues/2276), [#2458](https://github.com/ISISComputingGroup/IBEX/issues/2458)

<a name="noteLakeshore"></a>
##### Note: LakeShore #####

1. [Model 332](https://www.lakeshore.com/products/Cryogenic-Temperature-Controllers/Model-332/Pages/Overview.aspx).  Model 332 has now been superseded by [Model 335](https://www.lakeshore.com/products/Cryogenic-Temperature-Controllers/Model-335/Pages/Overview.aspx).
1. [Model 460](https://www.lakeshore.com/products/Gaussmeters/Model-460-3-Channel-Gaussmeter/Pages/Overview.aspx).

There are [EPICS drivers](http://www.aps.anl.gov/epics/modules/manufacturer.php#Lakeshore) for a variety of Lakeshore temperature controllers.

<a name="noteNeocera"></a>
##### Note: Neocera #####
Low temperature experiments?[Neocera LTC-21 Manual](http://www.learningace.com/doc/1930968/c158a999ade262112ff5748f23dbcb60/ltc-21-manual)

<a name="note-Oxford-ICE-Cube"></a>
##### Note: Oxford ICE Cube #####
What is the Oxford ICE Cube ?

<a name="noteCAEN"></a>
##### Note: CAEN #####
The [CAEN V895](http://www.caen.it/csite/CaenProd.jsp?parent=11&idmod=49) is a 16-channel Leading Edge Discriminator.

<a name="noteOxfordInstruments"></a>
##### Note: Oxford Instruments #####

1. Dilution fridge: [models](https://www.isis.stfc.ac.uk/Pages/Dilution-Refrigerators.aspx) to be determined.
   * Triton LabVIEW Driver : C:\LabVIEW Modules\Drivers\Triton
   * Triton Documentation : C:\LabVIEW Modules\Drivers\Triton\Documentation
1. Blue Cryostat: [models](https://www.isis.stfc.ac.uk/Pages/Oxford-Variox-Cryostats.aspx) to be determined.

<a name="noteCryomagnetics"></a>
##### Note: Cryomagnetics #####
1. LM500 model appears to have been superseded by [Model LM-510 Liquid Cryogen Monitor](https://www.cryomagnetics.com/products/model-lm-510-liquid-cryogen-monitor/).  [Spec sheet for the LM500](http://www.cryomagnetics.com/manuals/LM-500c.pdf) is still available. See also spec sheets and manual on [ICPDiscussions](http://www.facilities.rl.ac.uk/isis/computing/ICPdiscussions/Forms/AllItems.aspx?RootFolder=%2Fisis%2Fcomputing%2FICPdiscussions%2FCryogenics&FolderCTID=0x01200027AD8F05966A2748B3B04C98BB5B442B&View={F2C33C51-70E6-4343-B937-2C59A2568306}&InitialTabId=Ribbon%2EDocument&VisibilityContext=WSSTabPersistence).



## ARGUS SECI Configs ##
Document information about ARGUS SECI configs here.

Configuration Name                     | Sub-Configurations                                 | Last Accessed | Required |
---------------------------------------|----------------------------------------------------|---------------|----------|
ARGUS_place_holder1.conf             | -                                                  | dd/mm/yyyy    | -        |
ARGUS_place_holder2.conf             | -                                                  | dd/mm/yyyy    | -        |

## ARGUS Genie Scripts ##
Similarly, Document information about ARGUS SECI Genie scripts here.

## ARGUS Notes ##
ARGUS has the following specialist panels:
1. serial port commands - individual commands via serial port (cf. SDTEST)
1. ARGUS zero field controller
1. CHRONUS Danfysik
1. MUON Zero field controller (magnetselected.vi)
1. ARGUS Leiden Dilution Fridge
1. ARGUS Danfysik
1. ARGUS Zero field controller
1. PEARL pressure transducer
1. WISH Jaws
1. WISH Oscillating Radial Collimator


