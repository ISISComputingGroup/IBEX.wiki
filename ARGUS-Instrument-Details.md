This page collects information that will be useful for the implementation of the IBEX control system on ARGUS.
## Background & Timeline ##
ARGUS is a general purpose muon spectrometer at ISIS, on TS1. The [ARGUS](https://www.isis.stfc.ac.uk/Pages/argus.aspx) web page describes the background to the instrument.

## Control System ##
ARGUS will migrate from the SECI control system to the IBEX control system in MMMMMMMM YYYY.

## ARGUS Equipment ##
The equipment listed below is used on ARGUS. Please add new information (e.g. new items of equipment, new notes, information about drivers, etc. to this table).

Manufacturer | Model | Type | Connection | Driver | Notes |
------------ | ------------- | ------------- | ------------- | ------------- | -------------------------------------------
ISIS | DAE 2 | Detector Electronics | Ethernet | | [see DAE note](#note-dae)
ISIS | ??? | ISIS Vacuum System |  |  |[see Vacuum System note](#note-vacuum-system)
Pfeiffer | TPG300 | Vacuum Gauge | RS-232 | EPICS | [see Vacuum System note](#note-vacuum-system)
Eurotherm | Temperature Controller | All models at ISIS | RS-232 | [EPICS](http://www.aps.anl.gov/epics/modules/manufacturer.php#Eurotherm) | [see Eurotherm  note](#note-eurotherm)
Julabo | FP-50 | Water Bath | RS-232 | | [see Water Bath note](#note-water-baths)
Julabo | FP-52 | Water Bath | RS-232 | | [see Water Bath note](#note-water-baths)
[KEPCO](http://www.kepcopower.com/bop.htm) | BOP 100-10MG | Bi-Polar Power Supply | RS232 | #187 |[see Kepco note](#note-kepco)
Kepco | BIT 4886 | I/F card | GPIB, RS-232 | | [see Kepco note](#note-kepco)
Thurlby | EX355P | PSU | ??? | | [see Thurlby note](#note-thurlby)
Danfysik | 8000 | PSU | RS232 | DFKPS | [see Danfysik note](#note-danfysik)
TDK | Lambda Genesys | PSU | RS232 | TDK_ LAMBDA_ GENESYS | [see Genesys note](#note-genesys) |
Neocera | LTC-21 | Temperature Controller | RS-232 | | [see Neocera note](#note-neocera)
Oxford Instruments | Triton | Dilution Fridge | RS-232 | | [see Oxford Instruments note](#note-oxford-instruments)
Oxford Instruments | Mercury | Temperature Controller | RS-232 | | [see Oxford Instruments note](#note-oxford-instruments)
Oxford Instruments |  | Cryogenic Equipment | RS-232 | | [see Oxford Instruments note](#note-oxford-instruments)
LakeShore | 332 | Temperature Controller | RS-232 | [EPICS](http://www.aps.anl.gov/epics/modules/manufacturer.php#Lakeshore) | [see LakeShore note](#note-lakeshore )
Lakeshore | 372 | Temperature Controller |   |  | [see Lakeshore note](#note-lakeshore )
LakeShore | 460 | Gaussmeter | RS-232 | [EPICS](http://www.aps.anl.gov/epics/modules/manufacturer.php#Lakeshore) | [see LakeShore note](#note-lakeshore )
Cryomagnetics | LM500| Liquid Cryogen Level Monitor | RS-232 | | [see Cryomagnetics note](#note-cryomagnetics)
Leiden Cryogenics| GHS-2T-1T-700 | Dilution Fridge| | | [see Leiden Cryogenics note](#note-leiden-cryogenics)

##### Note: DAE #####
See multi-detector and single-detector below.
##### Note: Vacuum System #####
TPG300 support is implemented via [#216](https://github.com/ISISComputingGroup/IBEX/issues/216) and [#2063](https://github.com/ISISComputingGroup/IBEX/issues/2063)

##### Note: Eurotherm #####
[Eurotherms](http://www.facilities.rl.ac.uk/isis/computing/ICPdiscussions/ARGUS/ARGUS_Eurotherms.jpg) are used to control temperature Orange Cryostat, CCR and Furnace devices.

##### Note: Water Baths #####
1. Julabo Water Bath
   * no information on specific Julabo Water Baths - maybe ARGUS uses water baths from the pool?
   * consult the [Julabo commands](https://github.com/ISISComputingGroup/ibex_developers_manual/wiki/backend_system/IOCs/julabo_commands.xlsx) spreadsheet for specific details of which set of commands are used individual water baths.
1. See also [Water Baths](https://www.isis.stfc.ac.uk/Pages/Water-Baths.aspx) list

##### Note: Kepco #####
1. [Kepco BIT 4886](http://www.kepcopower.com/bit.htm) is an interface card for Kepco bi-polar ([BOP](http://www.kepcopower.com/bop.htm)) power supplies.  See also `C:\LabVIEW Modules\Drivers\Kepco 4886 Serial`
1. [Kepco BOP 100-10MG PSU](http://www.kepcopower.com/bophimod.htm).<br>  See also [#3005](https://github.com/ISISComputingGroup/IBEX/issues/3005)

##### Note: Thurlby #####
Thurlby EX355P PSU - see [#155](https://github.com/ISISComputingGroup/IBEX/issues/155) and [#198](https://github.com/ISISComputingGroup/IBEX/issues/198).

[Thurlby Thandar Instruments EX355P PSU](https://www.aimtti.com/product-category/dc-power-supplies/aim-ex-rseries)

##### Note: Danfysik #####
1. [Danfysik Power Supplies](http://www.danfysik.com/en/products/power-supplies/): model 8000 appears to have been superseded by model 8500.
1. [User and Software Manuals](http://www.facilities.rl.ac.uk/isis/computing/ICPdiscussions/Forms/AllItems.aspx?RootFolder=%2Fisis%2Fcomputing%2FICPdiscussions%2FPower%20Supplies&FolderCTID=0x01200027AD8F05966A2748B3B04C98BB5B442B&View={F2C33C51-70E6-4343-B937-2C59A2568306}&InitialTabId=Ribbon%2EDocument&VisibilityContext=WSSTabPersistence) for System 8500.
1. See [#1208](https://github.com/ISISComputingGroup/IBEX/issues/1208) for comms settings.

##### Note: Genesys #####
1. [TDK Lambda Genesys Power Supplies](https://uk.tdk-lambda.com/products/programmable-power-supplies/).
1. [Safety, User and Programming Manuals](http://www.facilities.rl.ac.uk/isis/computing/ICPdiscussions/Forms/AllItems.aspx?RootFolder=%2Fisis%2Fcomputing%2FICPdiscussions%2FPower%20Supplies&FolderCTID=0x01200027AD8F05966A2748B3B04C98BB5B442B&View={F2C33C51-70E6-4343-B937-2C59A2568306}&InitialTabId=Ribbon%2EDocument&VisibilityContext=WSSTabPersistence) for System 8500.
1. See also [#983](https://github.com/ISISComputingGroup/IBEX/issues/983), [#2276](https://github.com/ISISComputingGroup/IBEX/issues/2276), [#2458](https://github.com/ISISComputingGroup/IBEX/issues/2458)

##### Note: Neocera #####
Low temperature experiments?[Neocera LTC-21 Manual](http://www.submm.caltech.edu/~sharc/technical/LTC-21%20manual.pdf)

##### Note: Oxford Instruments #####
1. Dilution fridge: [models](https://www.isis.stfc.ac.uk/Pages/Dilution-Refrigerators.aspx) to be determined.
   * Triton LabVIEW Driver : `C:\LabVIEW Modules\Drivers\Triton`
   * Triton Documentation : `C:\LabVIEW Modules\Drivers\Triton\Documentation`
   * See also [#2915](https://github.com/ISISComputingGroup/IBEX/issues/2915)
1. Blue Cryostat: [models](https://www.isis.stfc.ac.uk/Pages/Oxford-Variox-Cryostats.aspx) to be determined.

##### Note: LakeShore #####
1. [Model 332](https://www.lakeshore.com/products/Cryogenic-Temperature-Controllers/Model-332/Pages/Overview.aspx) temperature controller.  Model 332 has now been superseded by [Model 335](https://www.lakeshore.com/products/Cryogenic-Temperature-Controllers/Model-335/Pages/Overview.aspx).
1. On muon instruments, the Triton fridges have an additional Lakeshore controller (the 372) to allow control and continuous readout of the sample temperature (the OI software doesn’t allow this using the in-built Lakeshore, despite the unit having a dedicated channel for the sample thermometry). 
1. [Model 372](https://www.lakeshore.com/products/categories/overview/temperature-products/ac-resistance-bridges/model-372-ac-resistance-bridge-temperature-controller) temperature controller.
1. [Model 460](https://www.lakeshore.com/products/Gaussmeters/Model-460-3-Channel-Gaussmeter/Pages/Overview.aspx) gaussmeter.  Model 460 has now been superseded by [Model F71](https://www.lakeshore.com/products/Gaussmeters/F71-F41-teslameters/Pages/Overview.aspx).
1. There are [EPICS drivers](https://epics-controls.org/resources-and-support/modules/hardware-support/) for a variety of Lakeshore devices.

##### Note: Cryomagnetics #####
1. LM500 model appears to have been superseded by [Model LM-510 Liquid Cryogen Monitor](https://www.cryomagnetics.com/products/model-lm-510-liquid-cryogen-monitor/).  [Spec sheet for the LM500](http://www.cryomagnetics.com/manuals/LM-500c.pdf) is still available. See also spec sheets and manual on [ICPDiscussions](http://www.facilities.rl.ac.uk/isis/computing/ICPdiscussions/Forms/AllItems.aspx?RootFolder=%2Fisis%2Fcomputing%2FICPdiscussions%2FCryogenics&FolderCTID=0x01200027AD8F05966A2748B3B04C98BB5B442B&View={F2C33C51-70E6-4343-B937-2C59A2568306}&InitialTabId=Ribbon%2EDocument&VisibilityContext=WSSTabPersistence).

##### Note: Leiden Cryogenics #####
1. ARGUS appears to have a Leiden Dilution Fridge.
   1. Manufacturer: [Leiden Cryogenics](https://leiden-cryogenics.com/)
   1. Manufacturer VI: `C:\LabVIEW Modules\Instruments\ARGUS\ARGUS - LEIDEN Dilution Fridge`
      * The VI appears to date from 2004.
      * This model of dilution fridge (the GHS-2T-1T-700) is probably obsolete.  It is no longer listed on the web-site.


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
1. ARGUS [zero field controller](https://github.com/ISISComputingGroup/ibex_developers_manual/wiki/Zero-field-controller)
1. CHRONUS Danfysik
1. MUON [Zero field controller (magnetselected.vi)](https://github.com/ISISComputingGroup/ibex_developers_manual/wiki/Zero-field-controller)
1. ARGUS Leiden Dilution Fridge
1. ARGUS Danfysik
1. ARGUS [Zero field controller](https://github.com/ISISComputingGroup/ibex_developers_manual/wiki/Zero-field-controller)

## Obsolete ARGUS Equipment & SECI Configs ##
The equipment listed below is referenced in SECI config files on ARGUS. It is highly likely that the config files are no longer relevant (they are old, dating from 2011 or 2012), therefore, the references are to devices that are obsolete or simply not used on ARGUS.

Manufacturer | Model | Type | Connection | Driver | Notes |
------------ | ------------- | ------------- | ------------- | ------------- | -------------------------------------------
ISIS | Mk3 | Chopper | N/A |     | [see Chopper note](#note-chopper)
GALIL | [DMC2280](http://www.galilmc.com/products/dmc-22x0.php) | Motion Controller | Ethernet | [EPICS](http://www.aps.anl.gov/epics/modules/manufacturer.php#Galil%20Motion%20Control) | | 
McLennan | PM600 | Motion Controller | RS-232 | [EPICS](http://www.aps.anl.gov/epics/modules/manufacturer.php#McLennan%20Servo%20Supplies) | [see McLennan note](#note-mclennan)
??? |  | 4-blade jaws |  |  | [see Jaws note](#note-jaws)

ARGUS has the following panels, which make reference to (probably obsolete or no longer used) devices:
1. PEARL pressure transducer
1. WISH Jaws
1. WISH Oscillating Radial Collimator

##### Note: Choppers #####
ARGUS has a Mk3 chopper. (well, actually, it doesn't) <br>

##### Note: Jaws #####
Provide information about ARGUS jaws (nope, it doesn't have jaws either).

##### Note: McLennan #####
Support for McLennan devices is well established (see [#1099](https://github.com/ISISComputingGroup/IBEX/issues/1099) and [#1100](https://github.com/ISISComputingGroup/IBEX/issues/1100) and subsequent tickets.
   * muon instruments don't use motors in their sample environment
