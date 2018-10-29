This page collects information that will be useful for the implementation of the IBEX control system on NIMROD.
## Background & Timeline ##
NIMROD is a diffractometer instrument at ISIS, on TS2. The [NIMROD](https://www.isis.stfc.ac.uk/Pages/NIMROD.aspx) web page describes the background to the instrument.

## Control System ##
NIMROD will migrate from the SECI control system to the IBEX control system in MMMMMM YYYY.

## NIMROD Equipment ##
The equipment listed below is used on NIMROD. Please add new information (e.g. new items of equipment, new notes, information about drivers, etc. to this table).

Manufacturer | Model | Type | Connection | Driver | Notes |
------------ | ------------- | ------------- | ------------- | ------------- | -------------------------------------------
ISIS | DAE 2 | Detector Electronics | Ethernet | | [see DAE note](#noteDAE)
ISIS | N/A | Chopper | N/A |     | [see Chopper note](#noteChopper)
GALIL | [DMC2280](http://www.galilmc.com/products/dmc-22x0.php) | Motion Controller | Ethernet | [EPICS](http://www.aps.anl.gov/epics/modules/manufacturer.php#Galil%20Motion%20Control) | | 
??? |  | 4-blade jaws |  |  | [see Jaws note](#noteJaws)
ISIS | ??? | ISIS Vacuum System |  |  |[see Vacuum System note](#noteVacuum)
Pfeiffer | TPG300 | Vacuum Gauge | RS-232 | EPICS | [see Vacuum System note](#noteVacuum)
Pfeiffer | TPG26x | Vacuum Gauge | RS-232 | EPICS | [see Vacuum Pump note](#noteVacuumPump)
Eurotherm | Temperature Controller | All models at ISIS | RS-232 | [EPICS](http://www.aps.anl.gov/epics/modules/manufacturer.php#Eurotherm) | [see Eurotherm  note](#noteEurotherm)
ISIS | NIMROD Sample Changer | Sample Changer | RS-232 | | [see NIMROD Sample Changer note](#noteSampleChanger)
Julabo | FP-50 | Water Bath | RS-232 | | [see Water Bath note](#noteWaterBath)
Julabo | FP-52 | Water Bath | RS-232 | | [see Water Bath note](#noteWaterBath)
Oerlikon | Centre One | Pressure Gauge | RS-232 | EPICS | [see Oerlikon note](#noteOerlikon)
MKS | PDR2000 | Pressure Transducer | RS-232 | [EPICS](http://www.aps.anl.gov/epics/modules/manufacturer.php#MKS) | [see MKS  note](#noteMKS)

<a name="noteDAE"></a>
##### Note: DAE #####
Main Detector banks + fixed monitors.

<a name="noteChopper"></a>
##### Note: Choppers #####
NIMROD has no choppers.

<a name="noteJaws"></a>
##### Note: Jaws #####
NIMROD has a 6 sets of 4-blade jaws controlled by Galils

<a name="noteVacuum"></a>
##### Note: Vacuum System #####
The vacuum pressure on NIMROD is the pressure in the NIMROD tank/chamber itself.  NIMROD only needs to monitor the vacuum pressure; scientists do not want to control the vacuum system from IBEX.  Scientists also monitor the pressure of the guide, also using a TPG300.
TPG300 support is implemented via [#216](https://github.com/ISISComputingGroup/IBEX/issues/216) and [#2063](https://github.com/ISISComputingGroup/IBEX/issues/2063)

<a name="noteVacuumPump"></a>
##### Note: Vacuum Pump #####
NIMROD uses a [vacuum pump](http://www.facilities.rl.ac.uk/isis/computing/ICPdiscussions/NIMROD/NIMROD_Turbo_Pump.jpg) (in conjunction with CCRs).  A TPG26x is used to measure the pressure.
TPG26x support was originally implemented via [#1411](https://github.com/ISISComputingGroup/IBEX/issues/1411), [#2379](https://github.com/ISISComputingGroup/IBEX/issues/2379) and [#2578](https://github.com/ISISComputingGroup/IBEX/issues/2578)

<a name="noteSampleChanger"></a>
##### Note: NIMROD Sample Changer #####
The [NIMROD sample changer] is a two-axis sample changer controlled by a Galil.

<a name="noteWaterBath"></a>
##### Note: Water Bath #####
NIMROD uses two types of water bath, both Julabo models: FP-50 and [FP-52](http://www.facilities.rl.ac.uk/isis/computing/ICPdiscussions/NIMROD/NIMROD_Julabo_FP52.jpg).  
See [supported Julabo models](https://github.com/ISISComputingGroup/ibex_developers_manual/wiki/Julabo) for more details.
NIMROD uses the FP-52 model of Julabo most frequently (+90%), used in conjunction with the [Sample Changer](#noteSampleChanger).  Sometimes NIMROD uses water as the coolant/heating medium; sometimes it uses oil or glycol as the coolant/heating medium (Julabo/Presto A40 device).

According to the [Water Baths](https://www.isis.stfc.ac.uk/Pages/Water-Baths.aspx) page, NIMROD uses WB21 (which is a Julabo FB52-SL).  This contradicts the above information.  The contradiction needs to be resolved.   The [Julabo Commands](https://github.com/ISISComputingGroup/ibex_developers_manual/wiki/backend_system/IOCs/julabo_commands.xlsx) spreadsheet indicates that WB21 is configured to use the "small" Julabo command set.

NIMROD also uses oil bath OB-1 (Presto A40 oil bath) from time to time.

<a name="noteOerlikon"></a>
##### Note: Oerlikon  #####
Oerlikon Centre-One pressure gauges appear to obsolete. A manual may be available.

<a name="noteMKS"></a>
##### Note: MKS PDR2000 Pressure Transducer #####
The [MKS PDR2000A](http://www.mksinst.com/product/Product.aspx?ProductID=175) provides power and readout up to two (2) Baratron® pressure transducers.

There are [EPICS drivers](http://www.aps.anl.gov/epics/modules/manufacturer.php#MKS%20Instruments) for a variety of MKS devices (although there is a driver for a PDR4000 pressure transducer, there does not appear to be one for a PDR2000).

**Note:** Please refer to ticket [#3962](https://github.com/ISISComputingGroup/IBEX/issues/3692) when implementing support for the PDR2000 on NIMROD.

## NIMROD SECI Configs ##
Document information about NIMROD SECI configs here.

Configuration Name                     | Sub-Configurations                                 | Last Accessed | Required |
---------------------------------------|----------------------------------------------------|---------------|----------|
NIMROD_place_holder1.conf              | -                                                  | dd/mm/yyyy    | -        |
NIMROD_place_holder2.conf              | -                                                  | dd/mm/yyyy    | -        |

## NIMROD Genie Scripts ##
Similarly, Document information about NIMROD SECI Genie scripts here.

## NIMROD Notes ##
Add any notes about special items of equipment, setup or conditions on NIMROD that might impact the deployment and configuration of IBEX.
