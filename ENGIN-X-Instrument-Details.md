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
ISIS | Monitors |  | | [#265](https://github.com/ISISComputingGroup/IBEX/issues/265) | [see Monitors note](#noteMonitors)
ISIS | Mk3 Chopper | Chopper | Ethernet/.NET | [#169](https://github.com/ISISComputingGroup/IBEX/issues/169) | [see Mk3 Chopper note](#noteMk3Chopper) |
GALIL | [DMC2280](http://www.galilmc.com/products/dmc-22x0.php) | Motion Controller | Ethernet | [EPICS](http://www.aps.anl.gov/epics/modules/manufacturer.php#Galil%20Motion%20Control) | | 
[LINMOT](http://www.linmot.com/) | [P0x-23](http://www.linmot.com/fileadmin//user_upload/Downloads/software-firmware/servo-drives/linmot-talk-1-3-x/UserManual_1r3_e_recent.pdf) | Linear Motors and Motion Controller | RS-232 |  | [see LinMot note](#noteLinMot) |
??? | ??? | 3 x 4-blade jaws |  |  | [see Jaws note](#noteJaws)
??? | ??? | 2 x collimators |  |  | [see Collimators note](#noteCollimators)
xxxx | 7-axis Sample Positioning System | | | [#435](https://github.com/ISISComputingGroup/IBEX/issues/435) | [see Sample Positioning System note](#noteSampleStack)
Cyberman(?)| 3-axis Sample Positioning System | | |  | [see Cyberman Positioning System note](#noteCyberman)
xxxx | xxxx | ISIS Vacuum System | N/A |  | Analog only.  No computer control.
xxxx | xxxxxxxxxxx | xxxxxxx | xxxxxxxxxxxxx | #NNNN | [see XXXX note](#noteXXXX)

<a name="noteDAE"></a>
##### Note: DAE #####
Main Detector banks (transmission bank and diffraction banks) + 2 monitors.

<a name="noteMonitors"></a>
##### Note: Monitors #####
2 fixed monitors.

<a name="noteXXXX"></a>
##### Note: XXXX #####
This is a note. 

<a name="noteMk3Chopper"></a>
##### Note: ISIS Mk3 Choppers #####
ENGIN-X has two ISIS Mk3 double-disk choppers.

<a name="noteLinMot"></a>
##### Note: LinMot #####
HRPD uses LinMot P0x-23 motors, controlled by LinMot drives.<br>
[LinMot User Manual](http://www.linmot.com/fileadmin//user_upload/Downloads/software-firmware/servo-drives/linmot-talk-1-3-x/UserManual_1r3_e_recent.pdf)

<a name="noteJaws"></a>
##### Note: Jaws #####
Three sets of 4-blade jaws.
1. Two sets of jaws are driven by LinMot P0x-23 motors.  Both these jaws sets are buried under shielding.
2. Third sets of jaws are currently also driven by LinMot P0x-23 motors, but _might_ be changed to Galil by September 2017.  These jaws are located near the beam snout (i.e. close to the sample).

<a name="noteCollimators"></a>
##### Note: Collimators #####
Two collimator units.  Each collimator is driven by a single Galil controlled axis.

<a name="noteSampleStack"></a>
##### Note: Sample Positioning System #####
Comprises upper and lower stacks.<br>
Lower stack has X, Y & Z translational degrees of freedom, plus rotational degree of freedom about the Z-axis. Z range = 0-1000mm, X & Y ranges = +/-500mm. Rotation is 0-370 degrees.<br>
Upper stack is an "off-the-shelf" tomography stack - 3 rotational degrees of freedom (see [Cyberman Positioning System note?](#noteCyberman)). <br>
All axis motors are controlled by Galil.<br>
ENGIN-X uses a jog box for positioning samples.  IBEX will need to work with the existing jog-box interlock mechanism (for safety reasons)<br>.
Note: ENGIN-X would like an IMAT-style tomography stack.  However, at the current time (April 2017), there are insufficient Galil axes on ENGIN-X to permit such a device to be used.  Need to wait until additional Galil axes can be made available.

<a name="noteCyberman"></a>
##### Note: Cyberman Positioning System #####
3 axis sample positioning system (manufactured by Cyberman?) - 3 degrees of freedom.  Currently has its own, independent control system (i.e. not controlled by IBEX or SECI).

## ENGIN-X SECI Configs ##
Document information about ENGIN-X SECI configs here.

## ENGIN-X Genie Scripts ##
Similarly, Document information about ENGIN-X SECI Genie scripts here.

## ENGIN-X Notes ##
Add any notes about special items of equipment, setup or conditions on ENGIN-X that might impact the deployment and configuration of IBEX.