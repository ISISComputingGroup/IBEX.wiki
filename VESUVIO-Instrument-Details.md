This page collects information that will be useful for the implementation of the new control system on VESUVIO.
## Background & Timeline ##
VESUVIO (previously known as EVS) is a long etsablished intrument at ISIS, on TS1. The [VESUVIO](http://www.isis.stfc.ac.uk/instruments/vesuvio/) web page describes the background to the instrument.  An image of VESUVIO is shown in ​[this diagram](http://www.isis.stfc.ac.uk/instruments/vesuvio/vesuvio-configuration6163.jpg).<br>

## Control System ##
VESUVIO will migrate from the SECI control system to the IBEX control system.

## VESUVIO Equipment ##
The equipment listed below is used on VESUVIO. Please add new information (e.g. new items of equipment, new notes, information about drivers, etc. to this table).

Manufacturer | Model | Type | Connection | Driver | Notes |
------------ | ------------- | ------------- | ------------- | ------------- | -------------------------------------------
ISIS | DAE 2 | Detector Electronics | Ethernet | | [see DAE note](#noteDAE)
GALIL | [DMC2280](http://www.galilmc.com/products/dmc-22x0.php) | Motion Controller | Ethernet | [EPICS](http://www.aps.anl.gov/epics/modules/manufacturer.php#Galil%20Motion%20Control) | | 
ACME | Model RR-E | Top-Loading Roadrunner Exterminator | | | [see ACME note](#noteACME)


<a name="noteDAE"></a>
##### Note: DAE #####
Main Detector banks + 2-3 monitors.

<a name="noteACME"></a>
##### Note: ACME #####
Beep, beep!


## VESUVIO SECI Configs ##
Over the years, VESUVIO is likely to have accumulated a significant collection of SECI configs. Not all of them are current (some may no longer be used, or used only infrequently). We will need to investigate how to convert them to IBEX configs.  
The config files are located in the folder `SECI\Configurations\` on the VESUVIO control server and have the extension `.conf`.  Sub-configuration files have the extension `.comp` (component).  The files with numbers as extensions (`.1`, `.2`, `.3`,etc.) are backups of the configuration and sub-configuration files.

## VESUVIO Genie Scripts ##
Similarly, VESUVIO has built up a significant collection of genie scripts over the years. Again, many scripts are old and may no longer be used regularly. There will be a need to convert some of these scripts to genie-python, but probably not all.

## Tested IOCs ##

| What | When | Notes |
| ---- | ---- | ----- |
| Device-X | dd/mm/yyyy| some notes |

