This page collects information that will be useful for the implementation of the new control system on ZOOM.
## Background & Timeline ##
The [​ZOOM](http://www.isis.stfc.ac.uk/instruments/zoom/zoom8060.html) web page describes the background to the instrument. Additional material is also available on the ​[ZOOM sharepoint](http://www.facilities.rl.ac.uk/isis/projects/ts2/phase2instruments/ZOOM/Forms/AllItems.aspx).  ZOOM is expected to have 36 motion axes.

The ZOOM shutter is due to open in September/October 2016 (see ​Phase II Delivery Report 03 09 14). 

## Control System ##
ZOOM will use the IBEX control system.

## ZOOM Equipment ##
The equipment listed below is to be used on ZOOM. Please add new information (e.g. new items of equipment, new notes, information about drivers, etc. to this table).

Manufacturer | Model | Type | Connection | Driver | Notes
------------ | ------------- | ------------- | ------------- | ------------- | -------------------------------------------
ISIS | Fast Shutter |  | OMRON |  | Front End 
ISIS | ISIS Double Disc Chopper | CHOPPER | Ethernet/.NET | #170 | Front End 
 |  | JAWS | | #179, #180 | Front End Vacuum Tank 
 |  | Polariser, guide & collimation unit (PGC) | |  | Front End Vacuum Tank.  1 horizontal motion axis controlling four 4m evacuated tubes.
 |  | JAWS | | #179, #180 | Front End Vacuum Tank 
 |  | Spin Flipper | |  | Fixed Collimation 
Delft | Spin Echo control system: [Delft RF Flipper Manual](http://www.facilities.rl.ac.uk/isis/computing/ICPdiscussions/Larmor/Delft_RF_Flipper_Manual.pdf) | SPIN ECHO | TBD | TBD | Fixed Collimation 
 |  | JAWS | | #179, #180 | Fixed Collimation 
 |  | Alignment Laser | |  | Blockhouse 
 |  | JAWS | | #179, #180 | Blockhouse 
[JJ XRAY](http://www.jjxray.dk/) | [7-axis Sample Stack](http://www.jjxray.dk/products/positioning/multi-axis-stages/sample-stacks) [Manual](http://www.facilities.rl.ac.uk/isis/computing/ICPdiscussions/Larmor/LARMOR%20JJXRAY%20SAMPLE%20STACK.pdf) | Sample Stack | | #304 | Blockhouse 
 | Sample Stack Translation (across beam) |  | |  | Blockhouse 
ISIS | Sample Stack Translation (along beam) |  | [#Beckhoff Beckhoff] |  | Blockhouse 
 |  | Pneumatic Shutter | OMRON |  | Blockhouse 
ISIS | Tank Translation |  | [#Beckhoff Beckhoff] |  | Blockhouse 
 |  | In/Out Monitor | | #267 | Tank 
 |  | JAWS | | #179, #180 | Tank 
 |  | Detector Motion System (DMS) | |  | Tank 
ISIS | DAE (2 or 3?) | Detector Electronics | Ethernet | #219 | Screened Room 
[CAEN](http://www.caen.it/csite/HomePage.jsp) | HT | Detector HV Control | Ethernet | ticket:214 | Screened Room 
OMRON |  | PLC | Ethernet | FINS, #217 | TBC 
[GALIL](http://www.galilmc.com/) | [DMC2280](http://www.galilmc.com/products/dmc-22x0.php) | Motion Controller | Ethernet | EPICS | Blockhouse x 1, Mezzanine x 4 
[BECKHOFF](http://www.beckhoff.co.uk/) |  | Motion Controller | TBC |  | TBC 
[Pfeiffer](http://www.pfeiffer-vacuum.com/products/measurement/container.action) | TPG300 | ISIS VACUUM SYSTEM | RS232 | ticket:218 | TBC - alongside PLCs 
[JULABO](http://www.julabo.com/us?p=1) | TBC | Water Bath | RS232 | #187, #188 | TBC 
 |  | PSU | TBC |  | TBC 
[OXFORD INSTRUMENTS](http://www.oxford-instruments.com/products) | ITC503 | Temp Controller | RS232 |  | TBC 
[OXFORD INSTRUMENTS](http://www.oxford-instruments.com/products) | ILM200 series | Helium Level Meter | RS232 | [EPICS](http://www.aps.anl.gov/epics/modules/manufacturer.php#Oxford%20Instruments) |  
[EUROTHERM](http://www.eurotherm.co.uk/) | All models at ISIS | Temp Controller | RS232 | [ EPICS](http://www.aps.anl.gov/epics/modules/manufacturer.php#Eurotherm) | TBC 
[THURLBY](http://www.tti-test.com/) | [EX355P](http://www.tti-test.com/products-tti/text-pages/psu-ex355p.htm) | DC Power Supply | RS232 | #156 | TBC 
[KEPCO](http://www.kepcopower.com/bop.htm) | TBC | Bi-Polar Power Supply | RS232 | #189 | TBC 
[TEKTRONIX](http://www.tek.com/oscilloscope#all) | [MSO 4104B](http://www.tek.com/oscilloscope/mso4000-dpo4000) | Oscilloscope | Ethernet | #234 | TBC 
[TEKTRONIX](http://www.tek.com/function-generator) | [AFG 3022B](http://www.tek.com/datasheet/signal-generator/afg3000-function-generator-arbitrary-function-generators) | Function Generator | Ethernet | #237 | TBC 
 |  | Sample Changer | [7-axis Sample Stack](http://www.jjxray.dk/products/positioning/multi-axis-stages/sample-stacks) | [[wiki:TwoTierSampleChanger]] - possibly | Sample Area 
[PI](http://www.physikinstrumente.com/en/index.php) | Rotation Stage | Nano-positioning Rotation Stage | RS232 | [AFG 3022B](http://www.physikinstrumente.com/en/products/prdetail.php?sortnr=1100018) [EPICS](http://www.aps.anl.gov/epics/modules/manufacturer.php#Physik%20Instrumente) | TBC 
[BIO-LOGIC](http://www.bio-logic.info/) |  | Stopped Flow Cell | RS232 |  | TBC 
 | 17T Cryomag | Super conducting magnet | RS232 |  | TBC 
[Scientific Magnetics](http://www.scientificmagnetics.co.uk/) |  | 3 Axis Super conducting magnet & VTI | RS232 |  | TBC 
[LAKESHORE](http://www.lakeshore.com/Pages/Home.aspx) | All models at ISIS |  | TBC |  | TBC 
SYRINGE PUMPS |  |  | RS232 |  | TBC 
[HITACHI](http://www.hitachi-hightech.com/global/about/corporate/group/hhs/)] | L-7100 | HPLC Pump | RS232 |  | TBC 
[Thermo Scientific (Haake)](http://www.thermoscientific.com/en/products/baths.html) |  | Water Bath | RS232 |  | TBC 
[HUBER](http://www.xhuber.de/en/home/) |  | Sample Stack | RS232 |  | TBC 
Thar |  | Pressure Cell | TBC |  | TBC 
[Goudsmit](http://www.goudsmit-magnetics.nl/NL/) | 1T Magnet | Magnet | TBC |  | TBC 
[Anton Paar](http://www.anton-paar.com/uk-en/products/group/rheometer/) |  | Rheometer |  |  | TBC 
ISIS |  | Couette Cell | [#MCLENNAN MCLENNAN] |  | TBC 
[MCLENNAN](http://www.mclennan.co.uk/) |  | Motion Controller | RS232 |  | TBC 
 |  | T-Jump Cell | RS232 |  | TBC 
 | Dynamic Light Scattering | DLS | TBC |  | TBC 
 |  | Raman Spectroscopy | TBC |  | TBC 
[LINKAM](http://www.linkam.co.uk/) |  |  | RS232 |  | TBC 
[KEITHLEY](http://www.keithley.co.uk/) | All models in use at ISIS |  | RS232, USB |  | TBC 

<a name="noteFastShutter"></a>
##### Note: Fast Shutter #####
Location: Front End<br>
As used on: SANS2D<br>
Due: Day 1<br>

<a name="noteDDChopper"></a>
##### Note: ISIS Double Disk Chopper #####
Location: Front End<br>
As used on: SANS2D<br>
Due: Day 1<br>

<a name="noteJaws"></a>
##### Note: Jaws #####
Location: Front End Vacuum Tank<br>
As used on: Many instruments<br>
Due: Day 1<br>
Testing Summer 2015<br>

<a name="notePGC"></a>
##### Note: Polariser, Guide & Collimator #####
Location: Front End Vacuum Tank<br>
Due: Day 1<br>
1 horizontal motion axis controlling four 4m evacuated tubes<br>

<a name="noteSpinFlipper"></a>
##### Note: SpinFlipper #####
Location: Fixed Collimation<br>
Due: Day 1<br>
4m evacuated tube & Spin-flipper unit<br>

<a name="noteSpinEcho"></a>
##### Note: Spin Echo System #####
Location: Fixed Collimation<br>
[LARMOR](https://github.com/ISISComputingGroup/IBEX/wiki/LARMOR-Instrument-Details)<br>
This is reliant on the test on LARMOR being successful, otherwise will be a new design<br>

<a name="noteLaser"></a>
##### Note: Alignment Laser #####
Location: Blockhouse<br>
Due: Day 1<br>
Single in/out axis<br>

<a name="noteJJXray"></a>
##### Note: JJ X-Ray #####
Location: Blockhouse<br>
[LARMOR](https://github.com/ISISComputingGroup/IBEX/wiki/LARMOR-Instrument-Details)<br>
Due: Day 1<br>

<a name="noteSampleStack"></a>
##### Note: SampleStack #####
Location: Blockhouse<br>
Due: Day 1<br>
1. Across beam: Alignement stage for reproducability<br>
2. Along beam: Monitoring only, no control required<br>

<a name="notePneumaticShutter"></a>
##### Note: Pneumatic Shutter #####
Location: Blockhouse<br>
As used on: SANS2D<br>
Due: Day 1<br>

<a name="noteTankTranslate"></a>
##### Note: Tank Translation #####
Location: Blockhouse<br>
Due: Day 1<br>
Monitoring only, no control required<br>

<a name="noteMonitor"></a>
##### Note: Monitor #####
Tank<br>
In/Out positioning - c.f. [LARMOR](https://github.com/ISISComputingGroup/IBEX/wiki/LARMOR-Instrument-Details),[IMAT](https://github.com/ISISComputingGroup/IBEX/wiki/IMAT-Instrument-Details),others<br>
Due: Day 1<br>

<a name="noteDMS"></a>
##### Note: Detector Motion System (DMS) #####
Tank<br>
Due: Day 1<br>
7 axes consisting of:

1. Baffle
1. Detector translation
1. Strip Beam Stop
1. 2x Disk Beam stop - x and y movement (total: 4 axes)

Testing Summer 2015 without computing control, but webcam support required.

<a name="noteDAE"></a>
##### Note: DAE #####
Screened Room<br>
As used on: Many instruments<br>
Due: Day 1<br>

<a name="noteCAEN"></a>
##### Note: CAEN HT #####
Screened Room<br>
[LARMOR](https://github.com/ISISComputingGroup/IBEX/wiki/LARMOR-Instrument-Details)<br>

<a name="noteOMRON"></a>
##### Note: OMRON PLC #####
Location: TBC<br>
[LARMOR](https://github.com/ISISComputingGroup/IBEX/wiki/LARMOR-Instrument-Details),[IMAT](https://github.com/ISISComputingGroup/IBEX/wiki/IMAT-Instrument-Details)<br>
There are up to three functions for the PLC(s) - exactly which are to be included in the computing control is TBC<br>

<a name="noteGalil"></a>
##### Note: Galil #####
Location: Blockhouse x 1, Mezzanine x 4<br>
As used on: Many instruments<br>
Due: Day 1<br>
There are at present 39 axes to be controlled via Galil<br>

<a name="noteBeckhoff"></a>
##### Note: Beckhoff #####
Location: TBC<br>
[IMAT](https://github.com/ISISComputingGroup/IBEX/wiki/IMAT-Instrument-Details)<br>
Control of the 2 axis is NOT required via the Beckhoff system, monitoring of the locations is - a read only driver will be required<br>

<a name="notePfeiffer"></a>
##### Note: Pfeiffer #####
Location: TBC - alongside PLCs<br>
[LARMOR](https://github.com/ISISComputingGroup/IBEX/wiki/LARMOR-Instrument-Details),[IMAT](https://github.com/ISISComputingGroup/IBEX/wiki/IMAT-Instrument-Details)<br>
Due: Day 1<br>

<a name="noteJulabo"></a>
##### Note: Julabo #####
Location: TBC<br>
[LARMOR](https://github.com/ISISComputingGroup/IBEX/wiki/LARMOR-Instrument-Details)<br>
Due: Day 1<br>

<a name="notePSU"></a>
##### Note: Power Supply Unit #####
Location: TBC<br>
Due: Day 1<br>
This is to control a magnet which will be linked to the interlocks, but there are no details at present<br>

<a name="noteOI_ITC503"></a>
##### Note: Oxford Instruments Temperature Controller #####
Model: ITC503<br>
Location: TBC<br>
[LARMOR](https://github.com/ISISComputingGroup/IBEX/wiki/LARMOR-Instrument-Details)<br>

<a name="noteOI_ILM200"></a>
##### Note: Oxford Instruments Helium Level Meter #####
Model: ILM200 series<br>
[LARMOR](https://github.com/ISISComputingGroup/IBEX/wiki/LARMOR-Instrument-Details)<br>

<a name="noteEurotherm"></a>
##### Note: Eurotherm #####
Model: all models at ISIS<br>
Location: TBC<br>
[LARMOR](https://github.com/ISISComputingGroup/IBEX/wiki/LARMOR-Instrument-Details)<br>
Due: Day 1<br>

<a name="noteThurlby"></a>
##### Note: Thurlby #####
Location: TBC<br>
[LARMOR](https://github.com/ISISComputingGroup/IBEX/wiki/LARMOR-Instrument-Details)<br>

<a name="notePfeiffer"></a>
##### Note: Pfeiffer #####
Location: TBC<br>
[LARMOR](https://github.com/ISISComputingGroup/IBEX/wiki/LARMOR-Instrument-Details)<br>

<a name="noteKEPCO"></a>
##### Note: KEPCO #####
Location: TBC<br>
[LARMOR](https://github.com/ISISComputingGroup/IBEX/wiki/LARMOR-Instrument-Details)<br>

<a name="noteTektronix"></a>
##### Note: Tektronix #####
1. Model: Oscilloscope
1. Model: Function Generator

Location: TBC<br>
[LARMOR](https://github.com/ISISComputingGroup/IBEX/wiki/LARMOR-Instrument-Details)<br>

<a name="noteSampleChanger"></a>
##### Note: SampleChanger #####
Sample Area<br>
[LARMOR](https://github.com/ISISComputingGroup/IBEX/wiki/LARMOR-Instrument-Details)<br>
Due: Day 1<br>
Same as As used on: SANS2D/LARMOR, translations done via sample stack<br>

<a name="notePI_Nano"></a>
##### Note: Physik Instrument #####
Model: Nano-positioning Rotation Stage<br>
[PI Software](http://www.physikinstrumente.com/en/products/prdetail.php?sortnr=1100018), [EPICS driver](http://www.aps.anl.gov/epics/modules/manufacturer.php#Physik%20Instrumente)<br>
Location: TBC<br>
[LARMOR](https://github.com/ISISComputingGroup/IBEX/wiki/LARMOR-Instrument-Details)<br>

<a name="noteBioLogic"></a>
##### Note: BioLogic #####
Model: Stopped Flow Cell<br>
Location: TBC<br>
[LARMOR](https://github.com/ISISComputingGroup/IBEX/wiki/LARMOR-Instrument-Details)<br>

<a name="noteSciMag"></a>
##### Note: Scientific Magnetics #####
Model: 3 Axis Super conducting magnet & VTI<br>
Location: TBC<br>
[LARMOR](https://github.com/ISISComputingGroup/IBEX/wiki/LARMOR-Instrument-Details)<br>

<a name="noteLakeshore"></a>
##### Note: Lakeshore #####
Model: all models at ISIS<br>
Location: TBC<br>
[LARMOR](https://github.com/ISISComputingGroup/IBEX/wiki/LARMOR-Instrument-Details)<br>

<a name="noteSyringePumps"></a>
##### Note: Pfeiffer #####
Model: all models at ISIS<br>
Location: TBC<br>
[LARMOR](https://github.com/ISISComputingGroup/IBEX/wiki/LARMOR-Instrument-Details)<br>

<a name="noteHitachi"></a>
##### Note: Hitachi #####
Model: L-7100, HPLC pump<br>
Location: TBC<br>
[LARMOR](https://github.com/ISISComputingGroup/IBEX/wiki/LARMOR-Instrument-Details)<br>

<a name="noteHaake"></a>
##### Note: Thermo Scientific (Haake) #####
Model: Water bath<br>
Location: TBC<br>
[LARMOR](https://github.com/ISISComputingGroup/IBEX/wiki/LARMOR-Instrument-Details)<br>

<a name="noteHuber"></a>
##### Note: HUBER #####
Model: Sample Stack<br>
As used on: SANS2D<br>
Location: TBC<br>

<a name="noteThar"></a>
##### Note: Thar #####
Model: Pressure Cell<br>
Location: TBC<br>
As used on: SANS2D, LOQ<br>

<a name="noteGoudsmit"></a>
##### Note: Goudsmit #####
Model: 1T Magnet<br>
Location: TBC<br>
As used on: SANS2D, LOQ<br>

<a name="noteAntonPaar"></a>
##### Note: Pfeiffer #####
Model: Rheometer<br>
Location: TBC<br>
As used on: SANS2D<br>
Currently controlled from a seperate PC<br>

<a name="noteCouette"></a>
##### Note: ISIS Couette Cell #####
Location: TBC<br>
LOQ<br>

<a name="noteMcLennan"></a>
##### Note: McLennan #####
Location: TBC<br>
As used on: Many instruments<br>

<a name="noteTJumpCell"></a>
##### Note: T-JumpCell #####
Location: TBC<br>
LOQ<br>

<a name="noteDLS"></a>
##### Note: Dynamic Light Scattering (DLS) #####
Location: TBC<br>
As used on: SANS2D<br>
There is an interaction with a LabVIEW function that ought to be reproduced.<br>

<a name="noteRaman"></a>
##### Note: Raman Spectroscopy  #####
Location: TBC<br>
INTER<br>
This may not have an existing interface, and may not need one<br>

<a name="noteLinkam"></a>
##### Note: Linkam #####
Location: TBC<br>
There are VIs for this<br>

<a name="noteKeithley"></a>
##### Note: Keithley #####
Model: all models in use at ISIS<br>
Location: TBC<br>
There are VIs for this<br>


