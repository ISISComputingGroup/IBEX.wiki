This page collects information that will be useful for the implementation of the IBEX control system on LET.

## Background & Timeline ##
LET is a cold neutron multi-chopper spectrometer on TS2 at ISIS. The [LET](http://www.isis.stfc.ac.uk/instruments/let/let6414.html) web page describes the background to the instrument.

## Control System ##
It is proposed to migrate from the SECI control system to the IBEX control system in time for Cycle 2018/04.
LET does currently use IBEX to control its SKF choppers (but that's all).

## LET Equipment ##
The equipment listed below is used on LET. Please add new information (e.g. new items of equipment, new notes, information about drivers, etc. to this table).

Manufacturer | Model | Type | Connection | Driver | Notes |
------------ | ------------- | ------------- | ------------- | ------------- | -------------------------------------------
ISIS | DAE 2 | Detector Electronics | Ethernet | | [see DAE note](#note-dae)
SKF | MB4150-G5 | Disk Chopper | Ethernet |  | [see High-Speed SKF Disk Chopper note](#note-high-speed-skf-disk-chopper) |
Astrium | TBD | Disk Chopper | TBD | .NET | [see High-Speed Astrium Disk Chopper note](#note-high-speed-astrium-disk-chopper) |
ISIS | Mk3 | Disk Chopper | Ethernet | .NET | [see ISIS Chopper note](#note-isis-disk-chopper) |
N/A | N/A | Jaws |  |  | [see Jaws note](#note-jaws)
[Pfeiffer](http://www.pfeiffer-vacuum.com/products/measurement/container.action) | TPG300 | ISIS Vacuum System | RS232 | [#216](https://github.com/ISISComputingGroup/IBEX/issues/216) |[see Pfeiffer note](#note-pfeiffer)
Eurotherm | Temperature Controller | All models at ISIS | RS-232 | [EPICS](http://www.aps.anl.gov/epics/modules/manufacturer.php#Eurotherm) | [see Eurotherm  note](#note-eurotherm)
ISIS | Orange Cryostat | Cryogenic System | RS-232 | | [see Orange Cryostat note](#note-orange-cryostat)
Oxford Instruments | Blue Cryostat| Cryogenic System | RS-232 | | [see Oxford Instruments note](#note-oxford-instruments)
??? | ??? | Dilution Fridge | RS-232 | | [see Oxford Instruments note](#note-oxford-instruments)
ISIS | ??? | He3 Flipper |  | | [see He3 Flipper Notes](#note-he3-flipper)
ISIS | Furnace | High temperature furnace | RS-232 | | [see Furnace note](#note-isis-high-temperature-furnace)
ISIS | 9T | Magnet | ??? | | [see 9T Magnet note](#note-isis-9t-chopper-magnet)
ISIS | ORC | Collimator | via Galil | | [see LET Notes](#let-notes)
ISIS | ??? | Sample Changer | via Galil | | [see LET Notes](#let-notes)
ISIS | ??? | Rotation Stage | via McLennan | | [see LET Notes](#let-notes)

##### Note: DAE #####
Main Detector banks + several fixed monitors.

##### Note: High-Speed SKF Disk Chopper #####
LET currently has 2 high-speed SKF choppers (same as IMAT).  These are currently controlled using a mini-IBEX system.
1. SKF G5 choppers also used on IMAT (see [#1907](https://github.com/ISISComputingGroup/IBEX/issues/1907)).
   * [SKF MB4150-G5 Chopper](http://www.skf.com/uk/products/magnetic-systems/magnetic-systems-applications/neutron-chopper-instrumentation/index.html)
   * [MBScope](http://www.skf.com/uk/products/magnetic-systems/software-downloads/MBScope-Beamline-software.html) software for SKF magnetic bearing choppers.

##### Note: High-Speed Astrium Disk Chopper #####
LET currently has 2 high-speed Astrium choppers.  ~These are due to be replaced by 2 new SKF choppers with 9-12 months (from September 2017).~  Latest news: The Astrium choppers will be replaced by SKG G5 choppers in early 2020.

The Astrium choppers are currently controlled by 2 VMs running on NDHLET (one VM per chopper).  The VMs communicate with the choppers, via a MOXA, using a .NET connection.

##### Note: ISIS Disk Chopper #####
LET currently has 1 Mk3 ISIS chopper.

##### Note: Jaws #####
Apparently, LET has no jaws.

##### Note: Pfeiffer #####
[Model TPG 300](https://www.pfeiffer-vacuum.com/en/products/measurement/modulline/controllers/?detailPdoId=3407), used for vacuum system read-back.

##### Note: Eurotherm #####
Eurotherms in use on LET.  Used to control temperature of all top-loading CCRs, Orange cryostats, heaters and furnaces.

##### Note: Orange Cryostat #####
Controlled via Eurotherm.

##### Note: Oxford Instruments #####
1. Dilution fridge: [models](https://www.isis.stfc.ac.uk/Pages/Dilution-Refrigerators.aspx) to be determined.
   * Triton LabVIEW Driver : C:\LabVIEW Modules\Drivers\Triton
   * Triton Documentation : C:\LabVIEW Modules\Drivers\Triton\Documentation
   * See also [#2915](https://github.com/ISISComputingGroup/IBEX/issues/2915)
1. Blue Cryostat: [models](https://www.isis.stfc.ac.uk/Pages/Oxford-Variox-Cryostats.aspx) to be determined.

##### Note: ISIS 9T Chopper Magnet #####
[ISIS 9T Chopper Magnet](https://www.isis.stfc.ac.uk/Pages/9T-chopper-magnet.aspx) 
See also:[IBEX Support for 9T chopper magnet](https://github.com/ISISComputingGroup/ibex_developers_manual/wiki/Cryogenics#9t-chopper-magnet).

##### Note: He3 Flipper #####
1. In development.  Check with scientists & cryogenics team.

##### Note: ISIS High temperature furnace #####
Controlled via Eurotherm.

## LET Notes ##
LET has the following specialist systems:
1. LET specific oscillating radial collimator.  Controlled by special program downloaded into Galil.
   1. See [2535](https://github.com/ISISComputingGroup/IBEX/issues/2535)
1. LET sample changer
1. LET rotation stage

## LET SECI Configs ##
LET has a number of SECI configurations, which need to be migrated.

## LET Genie Scripts ##
LET has a number of instrument specific Genie scripts. These need to be migrated to genie_python.

