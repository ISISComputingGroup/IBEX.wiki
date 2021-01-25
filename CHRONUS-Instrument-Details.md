This page collects information that will be useful for the implementation of the IBEX control system on CHRONUS.
## Background & Timeline ##
CHRONUS is an instrument on the RIKEN-RAL Muon Facility at ISIS, on TS1. The [CHRONUS](https://www.isis.stfc.ac.uk/Pages/CHRONUS.aspx) web page describes the background to the instrument.

## Control System ##
CHRONUS will migrate from the SECI control system to the IBEX control system in MMMMMMMM YYYY.

## CHRONUS Equipment ##
The equipment listed below is used on CHRONUS. Please add new information (e.g. new items of equipment, new notes, information about drivers, etc. to this table).

Manufacturer | Model | Type | Connection | Driver | Notes |
------------ | ------------- | ------------- | ------------- | ------------- | -------------------------------------------
ISIS | DAE 2 | Detector Electronics | Ethernet | | [see DAE note](#note-dae)
ISIS | ??? | ISIS Vacuum System |  |  |[see Vacuum System note](#note-vacuum-system)
Pfeiffer | TPG300 | Vacuum Gauge | RS-232 | EPICS | [see Vacuum System note](#note-vacuum-system)
Kepco | BIT 4886 | I/F card | GPIB, RS-232 | | [see Kepco note](#note-kepco)
Oxford Instruments | Triton | Dilution Fridge | RS-232 | | [see Oxford Instruments note](#note-oxford-instruments)
Oxford Instruments | Mercury | Temperature Controller | RS-232 | | [see Oxford Instruments note](#note-oxford-instruments)
Oxford Instruments |  | Cryogenic Equipment | RS-232 | | [see Oxford Instruments note](#note-oxford-instruments)
LakeShore | 332 | | RS-232 | [EPICS](http://www.aps.anl.gov/epics/modules/manufacturer.php#Lakeshore) | [see LakeShore note](#note-lakeshore )
Lakeshore | 372 | Temperature Controller |   |  | [see Lakeshore note](#note-lakeshore )
Cryomagnetics | LM500| Liquid Cryogen Level Monitor | RS-232 | | [see Cryomagnetics note](#note-cryomagnetics)

##### Note: DAE #####
See multi-detector and single-detector below.

##### Note: Vacuum System #####
TPG300 support is implemented via [#216](https://github.com/ISISComputingGroup/IBEX/issues/216) and [#2063](https://github.com/ISISComputingGroup/IBEX/issues/2063)

##### Note: Kepco #####
1. [Kepco BIT 4886](http://www.kepcopower.com/bit.htm) is an interface card for Kepco bi-polar ([BOP](http://www.kepcopower.com/bop.htm)) power supplies.  The fact that there is a Kepco interface card tends to imply that there is a Kepco power supply in the list of equipment on CHRONUS (but it does not seem to have been listed).

<a name="noteEurotherm"></a>
##### Note: Eurotherm #####
[Eurotherms](http://www.facilities.rl.ac.uk/isis/computing/ICPdiscussions/CHRONUS/CHRONUS_Eurotherms.jpg) are used to control temperature Orange Cryostat, CCR and Furnace devices.

##### Note: Lakeshore #####
1. [Model 332](https://www.lakeshore.com/products/Cryogenic-Temperature-Controllers/Model-332/Pages/Overview.aspx) temperature controller.  Model 332 has now been superseded by [Model 335](https://www.lakeshore.com/products/Cryogenic-Temperature-Controllers/Model-335/Pages/Overview.aspx).
1. [Model 372](https://www.lakeshore.com/products/categories/overview/temperature-products/ac-resistance-bridges/model-372-ac-resistance-bridge-temperature-controller) temperature controller.
1. On muon instruments, the Triton fridges have an additional Lakeshore controller (the 372) to allow control and continuous readout of the sample temperature (the OI software doesn’t allow this using the in-built Lakeshore, despite the unit having a dedicated channel for the sample thermometry). 
1. There are [EPICS drivers](https://epics-controls.org/resources-and-support/modules/hardware-support/) for a variety of Lakeshore devices.

##### Note: Oxford Instruments #####
1. Dilution fridge: [models](https://www.isis.stfc.ac.uk/Pages/Dilution-Refrigerators.aspx) to be determined.
   * Triton LabVIEW Driver : C:\LabVIEW Modules\Drivers\Triton
   * Triton Documentation : C:\LabVIEW Modules\Drivers\Triton\Documentation
   * See also [#2915](https://github.com/ISISComputingGroup/IBEX/issues/2915)
1. Blue Cryostat: [models](https://www.isis.stfc.ac.uk/Pages/Oxford-Variox-Cryostats.aspx) to be determined.

##### Note: Cryomagnetics #####
1. LM500 model appears to have been superseded by [Model LM-510 Liquid Cryogen Monitor](https://www.cryomagnetics.com/products/model-lm-510-liquid-cryogen-monitor/).  [Spec sheet for the LM500](http://www.cryomagnetics.com/manuals/LM-500c.pdf) is still available. See also spec sheets and manual on [ICPDiscussions](http://www.facilities.rl.ac.uk/isis/computing/ICPdiscussions/Forms/AllItems.aspx?RootFolder=%2Fisis%2Fcomputing%2FICPdiscussions%2FCryogenics&FolderCTID=0x01200027AD8F05966A2748B3B04C98BB5B442B&View={F2C33C51-70E6-4343-B937-2C59A2568306}&InitialTabId=Ribbon%2EDocument&VisibilityContext=WSSTabPersistence).


## CHRONUS SECI Configs ##
Document information about CHRONUS SECI configs here.

Configuration Name                     | Sub-Configurations                                 | Last Accessed | Required |
---------------------------------------|----------------------------------------------------|---------------|----------|
CHRONUS_place_holder1.conf             | -                                                  | dd/mm/yyyy    | -        |
CHRONUS_place_holder2.conf             | -                                                  | dd/mm/yyyy    | -        |

## CHRONUS Genie Scripts ##
Similarly, Document information about CHRONUS SECI Genie scripts here.

## CHRONUS Notes ##
CHRONUS has the following specialist panels:
1. ARGUS [zero field controller](https://github.com/ISISComputingGroup/ibex_developers_manual/wiki/Zero-field-controller)
1. CHRONUS Danfysik
1. MUON [Zero field controller (magnetselected.vi)](https://github.com/ISISComputingGroup/ibex_developers_manual/wiki/Zero-field-controller)

## Obsolete CHRONUS Equipment & SECI Configs ##
The equipment listed below is referenced in SECI config files on CHRONUS . It is highly likely that the config files are no longer relevant (they are old, dating from 2011 or 2012), therefore, the references are to devices that are obsolete or simply not used on CHRONUS .

Manufacturer | Model | Type | Connection | Driver | Notes |
------------ | ------------- | ------------- | ------------- | ------------- | -------------------------------------------
GALIL | [DMC2280](http://www.galilmc.com/products/dmc-22x0.php) | Motion Controller | Ethernet | [EPICS](http://www.aps.anl.gov/epics/modules/manufacturer.php#Galil%20Motion%20Control) | | 
McLennan | PM600 | Motion Controller | RS-232 | [EPICS](http://www.aps.anl.gov/epics/modules/manufacturer.php#McLennan%20Servo%20Supplies) | [see McLennan note](#note-mclennan)
??? |  | 4-blade jaws |  |  | [see Jaws note](#note-jaws)

##### Note: McLennan #####
Support for McLennan devices is well established (see [#1099](https://github.com/ISISComputingGroup/IBEX/issues/1099) and [#1100](https://github.com/ISISComputingGroup/IBEX/issues/1100) and subsequent tickets.

##### Note: Jaws #####
Provide information about CHRONUS jaws.
