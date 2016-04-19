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
ISIS | ISIS Double Disc Chopper | CHOPPER | Ethernet/.NET | ticket:170 | Front End 
 |  | JAWS | | ticket:179, ticket:180 | Front End Vacuum Tank 
 |  | Polariser, guide & collimation unit (PGC) | |  | Front End Vacuum Tank.  1 horizontal motion axis controlling four 4m evacuated tubes.
 |  | JAWS | | ticket:179, ticket:180 | Front End Vacuum Tank 
 |  | Spin Flipper | |  | Fixed Collimation 
Delft | Spin Echo control system: [Delft RF Flipper Manual](http://www.facilities.rl.ac.uk/isis/computing/ICPdiscussions/Larmor/Delft_RF_Flipper_Manual.pdf) | SPIN ECHO | TBD | TBD | Fixed Collimation 
 |  | JAWS | | ticket:179, ticket:180 | Fixed Collimation 
 |  | Alignment Laser | |  | Blockhouse 
 |  | JAWS | | ticket:179, ticket:180 | Blockhouse 
[JJ XRAY](http://www.jjxray.dk/) | [7-axis Sample Stack](http://www.jjxray.dk/products/positioning/multi-axis-stages/sample-stacks) [Manual](http://www.facilities.rl.ac.uk/isis/computing/ICPdiscussions/Larmor/LARMOR%20JJXRAY%20SAMPLE%20STACK.pdf) | Sample Stack | | ticket:304 | Blockhouse 
 | Sample Stack Translation (across beam) |  | |  | Blockhouse 
ISIS | Sample Stack Translation (along beam) |  | [#Beckhoff Beckhoff] |  | Blockhouse 
 |  | Pneumatic Shutter | OMRON |  | Blockhouse 
ISIS | Tank Translation |  | [#Beckhoff Beckhoff] |  | Blockhouse 
 |  | In/Out Monitor | | ticket:267 | Tank 
 |  | JAWS | | ticket:179, ticket:180 | Tank 
 |  | Detector Motion System (DMS) | |  | Tank 
ISIS | DAE (2 or 3?) | Detector Electronics | Ethernet | ticket:219 | Screened Room 
[CAEN](http://www.caen.it/csite/HomePage.jsp) | HT | Detector HV Control | Ethernet | ticket:214 | Screened Room 
OMRON |  | PLC | Ethernet | FINS, ticket:217 | TBC 
[GALIL](http://www.galilmc.com/) | [DMC2280](http://www.galilmc.com/products/dmc-22x0.php) | Motion Controller | Ethernet | EPICS | Blockhouse x 1, Mezzanine x 4 
[BECKHOFF](http://www.beckhoff.co.uk/) |  | Motion Controller | TBC |  | TBC 
[Pfeiffer](http://www.pfeiffer-vacuum.com/products/measurement/container.action) | TPG300 | ISIS VACUUM SYSTEM | RS232 | ticket:218 | TBC - alongside PLCs 
[JULABO](http://www.julabo.com/us?p=1) | TBC | Water Bath | RS232 | ticket:187, ticket:188 | TBC 
 |  | PSU | TBC |  | TBC 
[OXFORD INSTRUMENTS](http://www.oxford-instruments.com/products) | ITC503 | Temp Controller | RS232 |  | TBC 
[OXFORD INSTRUMENTS](http://www.oxford-instruments.com/products) | ILM200 series | Helium Level Meter | RS232 | [EPICS](http://www.aps.anl.gov/epics/modules/manufacturer.php#Oxford%20Instruments) |  
[EUROTHERM](http://www.eurotherm.co.uk/) | All models at ISIS | Temp Controller | RS232 | [ EPICS](http://www.aps.anl.gov/epics/modules/manufacturer.php#Eurotherm) | TBC 
[THURLBY](http://www.tti-test.com/) | [EX355P](http://www.tti-test.com/products-tti/text-pages/psu-ex355p.htm) | DC Power Supply | RS232 | ticket:156 | TBC 
[KEPCO](http://www.kepcopower.com/bop.htm) | TBC | Bi-Polar Power Supply | RS232 | ticket:189 | TBC 
[TEKTRONIX](http://www.tek.com/oscilloscope#all) | [MSO 4104B](http://www.tek.com/oscilloscope/mso4000-dpo4000) | Oscilloscope | Ethernet | ticket:234 | TBC 
[TEKTRONIX](http://www.tek.com/function-generator) | [AFG 3022B](http://www.tek.com/datasheet/signal-generator/afg3000-function-generator-arbitrary-function-generators) | Function Generator | Ethernet | ticket:237 | TBC 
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

