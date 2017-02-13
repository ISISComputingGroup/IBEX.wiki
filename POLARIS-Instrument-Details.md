This page collects information that will be useful for the implementation of the IBEX control system on POLARIS.
## Background & Timeline ##
POLARIS is a diffractometer instrument at ISIS, on TS1. The [POLARIS](http://www.isis.stfc.ac.uk/instruments/polaris/polaris4643.html) web page describes the background to the instrument.

## Control System ##
POLARIS will migrate from the SECI control system to the IBEX control system.

## POLARIS Equipment ##
The equipment listed below is used on POLARIS. Please add new information (e.g. new items of equipment, new notes, information about drivers, etc. to this table).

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

## POLARIS SECI Configs ##
Document information about POLARIS SECI configs here.

## POLARIS Genie Scripts ##
Similarly, document information about SECI Genie scripts currently used on POLARIS here.

## POLARIS Notes ##
Add any notes about special items of equipment, setup or conditions on POLARIS that might impact the deployment and configuration of IBEX.
