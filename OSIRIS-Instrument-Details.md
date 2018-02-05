This page collects information that will be useful for the implementation of the new control system on OSIRIS.
## Background & Timeline ##
OSIRIS is a long established instrument at ISIS, on TS1. The [OSIRIS](http://www.isis.stfc.ac.uk/instruments/osiris/osiris4667.html) web page describes the background to the instrument.  A schematic layout of OSIRIS is shown in ​[this diagram](http://www.isis.stfc.ac.uk/images/instruments/osiris/osiris-design-6096.jpg).<br>
OSIRIS shares a port with [IRIS](http://www.isis.stfc.ac.uk/instruments/iris/iris4691.html). We may need to have a way of sharing information between the IRIS and OSIRIS control systems. It might also be worth migrating IRIS and ​OSIRIS to IBEX at the same time. 

## Control System ##
OSIRIS will migrate from the SECI control system to the IBEX control system.

## OSIRIS Equipment ##
The equipment listed below is used on OSIRIS. Please add new information (e.g. new items of equipment, new notes, information about drivers, etc. to this table).

Manufacturer | Model | Type | Connection | Driver | Notes |
------------ | ------------- | ------------- | ------------- | ------------- | -------------------------------------------
ISIS | DAE 2 | Detector Electronics | Ethernet | | [see DAE note](#noteDAE)
GALIL | [DMC2280](http://www.galilmc.com/products/dmc-22x0.php) | Motion Controller | Ethernet | [EPICS](http://www.aps.anl.gov/epics/modules/manufacturer.php#Galil%20Motion%20Control) | | 
[Pfeiffer](https://www.pfeiffer-vacuum.com/en/products/) | TPG 26x | ISIS Vacuum System | RS232 | | [see Pfeiffer note](#notePfeiffer)
[Pfeiffer](https://www.pfeiffer-vacuum.com/en/products/) | TPG 300 | ISIS Vacuum System | RS232 | #216 | [see Pfeiffer note](#notePfeiffer)
ISIS | Mk3 Chopper | Chopper | Ethernet/.NET | #169 | 
[McLennan](http://www.mclennan.co.uk/) | PM600 | Motion Controller | RS-232 | [EPICS](http://www.aps.anl.gov/epics/modules/manufacturer.php#McLennan%20Servo%20Supplies) | [see McLennan note](#noteMcLennan)
Oxford Instruments | Dilution Fridge | Cryogenic System | RS-232 | | [see Oxford Instruments note](#noteOxfordInstruments)
Oxford Instruments | Blue Cryostat | Cryogenic System | RS-232 | [EPICS](http://www.aps.anl.gov/epics/modules/manufacturer.php#Oxford%20Instruments) | [see Oxford Instruments note](#noteOxfordInstruments)
Oxford Instruments | Triton | Cryogen-Free Dilution Fridge | Ethernet | | [see Oxford Instruments note](#noteOxfordInstruments)
[LakeShore](http://www.lakeshore.com/Pages/Home.aspx) | 218 | | RS-232 | [EPICS](http://www.aps.anl.gov/epics/modules/manufacturer.php#Lakeshore) | [see LakeShore note](#noteLakeshore )
Neocera | LTC-21 | Temperature Controller | RS-232 | | [see Neocera note](#noteNeocera)
Thurlby-Thandar | TSX-1820P | PSU | RS-232 | [EPICS](http://www.aps.anl.gov/epics/modules/manufacturer.php#Thurlby%20Thandar%20Instruments%20%28TTi%29) | [see Thurlby note](#noteThurlby)

<a name="noteDAE"></a>
##### Note: DAE #####
Main Detector banks + 2-3 monitors.

<a name="notePfeiffer"></a>
##### Note: Pfeiffer #####

1. Model TPG 26x
2. [Model TPG 300](https://www.pfeiffer-vacuum.com/en/products/measurement/modulline/controllers/?detailPdoId=3407)

<a name="noteMcLennan"></a>
##### Note: McLennan #####
Controls Rotating centre-stick, McLennan-Newport Rotation Stage, Rotating Polarizer 

<a name="noteOxfordInstruments"></a>
##### Note: Oxford Instruments #####

1. Dilution fridge: [models](http://www.isis.stfc.ac.uk/sample-environment/low-temperature/dilution-refrigerators/dilution-refrigerators8825.html) to be determined.
2. Blue Cryostat: [models](http://www.isis.stfc.ac.uk/sample-environment/low-temperature/cryostats/cryostats8445.html) to be determined.
3. Triton: Cryogen-Free Dilution Fridge

<a name="noteLakeshore"></a>
##### Note: LakeShore #####
[Model 218](http://www.lakeshore.com/products/Cryogenic-Temperature-Monitors/Model-218/Pages/Overview.aspx): Monitors temperature of Analyser Banks

<a name="noteNeocera"></a>
##### Note: Neocera #####
_no comment (as yet)_

<a name="noteThurlby"></a>
##### Note: Thurlby #####
Model number is assumed (need to check and then update this comment).

## OSIRIS SECI Configs ##
Over the years, OSIRIS has built up a significant collection of SECI configs. Not all of them are current (some may no longer be used, or used only infrequently). We will need to investigate how to convert them to IBEX configs.  The config files are located in the folder `SECI\Configurations\` on the control server and have the extension `.conf`.  Sub-configuration files have the extension `.comp` (component).  The files with numbers as extensions (`.1`,`.2`,`.3`,etc.) are backups of the configuration and sub-configuration files.  The current list of OSIRIS configs is listed on [trac](https://trac.isis.rl.ac.uk/ICP/wiki/OSIRIS).


## OSIRIS Genie Scripts ##
Similarly, OSIRIS has built up a significant collection of genie scripts over the years. Again, many scripts are old and may no longer be used regularly. Most runs on OSIRIS are controlled via scripts. There will be a need to convert some of these scripts to genie-python, but probably not all.

UPDATE (11/01/2016) Franz has explained how the scripts are used: Usually, each time a user arrives to perform an experiment, they would create a new script by modifying an existing one and alter the appropriate parameters. There is NO common set of OSIRIS specific scripts and/or routines that are included in every new script.  Therefore a conversion of OSIRIS scripts to Genie-Python couldn't be done en-masse. Although a few examples could be carefully chosen for users to work from.

The current list of OSIRIS genie scripts is listed on [trac](https://trac.isis.rl.ac.uk/ICP/wiki/OSIRIS).