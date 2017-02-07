This page collects information that will be useful for the implementation of the IBEX control system on GEM.
## Background & Timeline ##
GEM is a diffractometer instrument at ISIS, on TS1. The [GEM](http://www.isis.stfc.ac.uk/instruments/gem/gem2467.html) web page describes the background to the instrument.

## Control System ##
GEM will migrate from the SECI control system to the IBEX control system.

## GEM Equipment ##
The equipment listed below is used on GEM. Please add new information (e.g. new items of equipment, new notes, information about drivers, etc. to this table).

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

## GEM SECI Configs ##
Document information about GEM SECI configs here.

## GEM Genie Scripts ##
Similarly, Document information about GEM SECI Genie scripts here.

## GEM Notes ##
Add any notes about special items of equipment, setup or conditions on GEM that might impact the deployment and configuration of IBEX.
