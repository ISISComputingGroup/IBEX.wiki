This page collects information that will be useful for the implementation of the IBEX control system on HRPD.
## Background & Timeline ##
HRPD, the High Resolution Powder Diffractometer is an instrument on TS1 at ISIS.  It is the highest resolution neutron powder diffractometer of its type in the world.  The [HRPD](http://www.isis.stfc.ac.uk/instruments/hrpd/hrpd.html) web page describes the background to the instrument.

## Control System ##
HRPD will migrate from the SECI control system to the IBEX control system.

## HRPD Equipment ##
The equipment listed below is used on HRPD. Please add new information (e.g. new items of equipment, new notes, information about drivers, etc. to this table).

Manufacturer | Model | Type | Connection | Driver | Notes |
------------ | ------------- | ------------- | ------------- | ------------- | -------------------------------------------
ISIS | DAE 2 | Detector Electronics | Ethernet | | [see DAE note](#noteDAE)
GALIL | [DMC2280](http://www.galilmc.com/products/dmc-22x0.php) | Motion Controller | Ethernet | [EPICS](http://www.aps.anl.gov/epics/modules/manufacturer.php#Galil%20Motion%20Control) | | 
ISIS | Mk3 Chopper | Chopper | Ethernet/.NET | #169 | 
xxxx | xxxxxxxxxxx | xxxxxxx | xxxxxxxxxxxxx | #NNNN | [see XXXX note](#noteXXXX)

<a name="noteDAE"></a>
##### Note: DAE #####
Main Detector banks + 2-3 monitors.

<a name="noteXXXX"></a>
##### Note: XXXX #####
This is a note. 

## HRPD SECI Configs ##
Document information about HRPD SECI configs here.

## HRPD Genie Scripts ##
Similarly, Document information about HRPD SECI Genie scripts here.

## HRPD Notes ##
Add any notes about special items of equipment, setup or conditions on HRPD that might impact the deployment and configuration of IBEX.
