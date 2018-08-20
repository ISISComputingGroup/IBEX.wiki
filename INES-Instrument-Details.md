This page collects information that will be useful for the implementation of the IBEX control system on INES.
## Background & Timeline ##
INES is a powder diffractometer instrument at ISIS, on TS1. The [INES](https://www.isis.stfc.ac.uk/Pages/ines.aspx) web page describes the background to the instrument.

## Control System ##
INES will migrate from the SECI control system to the IBEX control system in late October 2018 (prior to Cycle 2018/03).

## INES Equipment ##
The equipment listed below is used on INES. Please add new information (e.g. new items of equipment, new notes, information about drivers, etc. to this table).

Manufacturer | Model | Type | Connection | Driver | Notes |
------------ | ------------- | ------------- | ------------- | ------------- | -------------------------------------------
ISIS | DAE 2 | Detector Electronics | Ethernet | | [see DAE note](#noteDAE)
ISIS | Mk3 | Chopper | N/A |     | [see Chopper note](#noteChopper)
GALIL | [DMC2280](http://www.galilmc.com/products/dmc-22x0.php) | Motion Controller | Ethernet | [EPICS](http://www.aps.anl.gov/epics/modules/manufacturer.php#Galil%20Motion%20Control) | | 
??? |  | 4-blade jaws |  |  | [see Jaws note](#noteJaws)
ISIS | ??? | ISIS Vacuum System |  |  |[see Vacuum System note](#noteVacuum)
Pfeiffer | TPG300 | Vacuum Gauge | RS-232 | EPICS | [see Vacuum System note](#noteVacuum)
Eurotherm | Temperature Controller | All models at ISIS | RS-232 | [EPICS](http://www.aps.anl.gov/epics/modules/manufacturer.php#Eurotherm) | [see Eurotherm  note](#noteEurotherm)
Keithley | 2410 | Source Meter | RS-232 | | [see Keithley note](#noteKeithley)

<a name="noteDAE"></a>
##### Note: DAE #####
See multi-detector and single-detector below.

<a name="noteChopper"></a>
##### Note: Choppers #####
INES has a Mk3 chopper.<br>

<a name="noteJaws"></a>
##### Note: Jaws #####
Provide information about INES jaws.

<a name="noteVacuum"></a>
##### Note: Vacuum System #####
TPG300 support is implemented via [#216](https://github.com/ISISComputingGroup/IBEX/issues/216) and [#2063](https://github.com/ISISComputingGroup/IBEX/issues/2063)

<a name="noteEurotherm"></a>
##### Note: Eurotherm #####
[Eurotherms](http://www.facilities.rl.ac.uk/isis/computing/ICPdiscussions/INES/INES_Eurotherms.jpg) are used to control temperature Orange Cryostat, CCR and Furnace devices.

<a name="noteKeithley"></a>
##### Note: Keithley #####
1. [Keithley 2400 Series Source Meter](https://uk.tek.com/keithley-source-measure-units/keithley-smu-2400-series-sourcemeter).<br>
See also tickets [#1826](https://github.com/ISISComputingGroup/IBEX/issues/1826), [#2695](https://github.com/ISISComputingGroup/IBEX/issues/2695), [#2801](https://github.com/ISISComputingGroup/IBEX/issues/2801) and [#3176](https://github.com/ISISComputingGroup/IBEX/issues/3176).

## INES SECI Configs ##
Document information about INES SECI configs here.

Configuration Name                     | Sub-Configurations                                 | Last Accessed | Required |
---------------------------------------|----------------------------------------------------|---------------|----------|
INES_place_holder1.conf             | -                                                  | dd/mm/yyyy    | -        |
INES_place_holder2.conf             | -                                                  | dd/mm/yyyy    | -        |

## INES Genie Scripts ##
Similarly, Document information about INES SECI Genie scripts here.

## INES Notes ##
INES has the following specialist panels:
1. INES IV
1. GEM Jaws (**Note:** GEM has been upgraded and now has new jaws.  "GEM Jaws" may refer to the old GEM jaws.)
1. Walter SE `Rotacq2` (**Note:** What is this?)

INES has the following devices under motion control:
1. Goniometer
1. Jaws
1. Sample Changer
1. Transmission Monitor
1. XYZ Table
