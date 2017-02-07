This page collects information that will be useful for the implementation of the IBEX control system on ENGIN-X.
## Background & Timeline ##
ENGIN-X is a long established instrument at ISIS, on TS1. The [ENGIN-X](http://www.isis.stfc.ac.uk/instruments/engin-x/engin-x2900.html) web page describes the background to the instrument.  ENGIN-X is dedicated to engineering science experiments. It is optimized for the measurement of strain, and thus stress, deep within crystalline materials.

## Control System ##
ENGIN-X will migrate from the SECI control system to the IBEX control system.

## ENGIN-X Equipment ##
The equipment listed below is used on ENGIN-X. Please add new information (e.g. new items of equipment, new notes, information about drivers, etc. to this table).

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

## ENGIN-X SECI Configs ##
Document information about ENGIN-X SECI configs here.

## ENGIN-X Genie Scripts ##
Similarly, Document information about ENGIN-X SECI Genie scripts here.

## ENGIN-X Notes ##
Add any notes about special items of equipment, setup or conditions on ENGIN-X that might impact the deployment and configuration of IBEX.