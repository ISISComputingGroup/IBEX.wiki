This page collects information that will be useful for the implementation of the IBEX control system on SXD.
## Background & Timeline ##
SXD is a Single Crystal Diffractometer, on TS1, which uses the time-of-flight techniques. The [SXD](https://www.isis.stfc.ac.uk/Pages/SXD.aspx) web page describes the background to the instrument.

## Control System ##
SXD will migrate from the SECI control system to the IBEX control system in MMMMMMMM YYYY.

## SXD Equipment ##
The equipment listed below is used on SXD. Please add new information (e.g. new items of equipment, new notes, information about drivers, etc. to this table).

Manufacturer | Model | Type | Connection | Driver | Notes |
------------ | ------------- | ------------- | ------------- | ------------- | -------------------------------------------
ISIS | DAE 2 | Detector Electronics | Ethernet | | [see DAE note](#noteDAE)
GALIL | [DMC2280](http://www.galilmc.com/products/dmc-22x0.php) | Motion Controller | Ethernet | [EPICS](http://www.aps.anl.gov/epics/modules/manufacturer.php#Galil%20Motion%20Control) | | 
McLennan | PM600 | Motion Controller | RS-232 | [EPICS](http://www.aps.anl.gov/epics/modules/manufacturer.php#McLennan%20Servo%20Supplies) | [see McLennan note](#noteMcLennan)
[LINMOT](http://www.linmot.com/) | [P0x-23](http://www.linmot.com/fileadmin//user_upload/Downloads/software-firmware/servo-drives/linmot-talk-1-3-x/UserManual_1r3_e_recent.pdf) | Linear Motors and Motion Controller | RS-232 | [#2098](https://github.com/ISISComputingGroup/IBEX/issues/2098) | [see LinMot note](#noteLinMot) |
??? |  | 4-blade jaws |  |  | [see Jaws note](#noteJaws)
ISIS | ??? | ISIS Vacuum System |  |  |[see Vacuum System note](#noteVacuum)
Pfeiffer | TPG300 | Vacuum Gauge | RS-232 | EPICS | [see Vacuum System note](#noteVacuum)
Eurotherm | Temperature Controller | All models at ISIS | RS-232 | [EPICS](http://www.aps.anl.gov/epics/modules/manufacturer.php#Eurotherm) | [see Eurotherm  note](#noteEurotherm)
Keithley | 2410 | Source Meter | RS-232 | | [see Keithley note](#noteKeithley)
Kammrath and Weiss | DDS 32 | Tensile Rig | RS-232 | | [see Kammrath and Weiss note](#noteKammrathWeiss)
Neocera | LTC-21 | Temperature Controller | RS-232 | | [see Neocera note](#noteNeocera)
ISIS | ??? | Helium Gauge |  |  |[see Helium Gauge note](#noteHeliumGauge)

<a name="noteDAE"></a>
##### Note: DAE #####
See multi-detector and single-detector below.

<a name="noteMcLennan"></a>
##### Note: McLennan #####
Support for McLennan devices is well established (see [#1099](https://github.com/ISISComputingGroup/IBEX/issues/1099) and [#1100](https://github.com/ISISComputingGroup/IBEX/issues/1100) and subsequent tickets.

<a name="noteLinMot"></a>
##### Note: LinMot #####
SXD uses LinMot P0x-23 motors to move its jaws, controlled by LinMot drives.<br>
[LinMot User Manual](http://www.linmot.com/fileadmin//user_upload/Downloads/software-firmware/servo-drives/linmot-talk-1-3-x/UserManual_1r3_e_recent.pdf)

<a name="noteJaws"></a>
##### Note: Jaws #####
Provide information about SXD jaws.

<a name="noteVacuum"></a>
##### Note: Vacuum System #####
TPG300 support is implemented via [#216](https://github.com/ISISComputingGroup/IBEX/issues/216) and [#2063](https://github.com/ISISComputingGroup/IBEX/issues/2063)

<a name="noteEurotherm"></a>
##### Note: Eurotherm #####
[Eurotherms](http://www.facilities.rl.ac.uk/isis/computing/ICPdiscussions/SXD/SXD_Eurotherms.jpg) are used to control temperature Orange Cryostat, CCR and Furnace devices.

<a name="noteKeithley"></a>
##### Note: Keithley #####
1. [Keithley 2400 Series Source Meter](https://uk.tek.com/keithley-source-measure-units/keithley-smu-2400-series-sourcemeter).<br>
See also tickets [#1826](https://github.com/ISISComputingGroup/IBEX/issues/1826), [#2695](https://github.com/ISISComputingGroup/IBEX/issues/2695), [#2801](https://github.com/ISISComputingGroup/IBEX/issues/2801) and [#3176](https://github.com/ISISComputingGroup/IBEX/issues/3176).

<a name="note KammrathWeiss"></a>
##### Note: Kammrath and Weiss #####
1. [Kammrath and Weiss](https://www.kammrath-weiss.com/en/products/materials/tensile-compression.html).<br>
   * See also ticket [#2681](https://github.com/ISISComputingGroup/IBEX/issues/2681)

<a name="noteNeocera"></a>
##### Note: Neocera #####
Low temperature experiments?[Neocera LTC-21 Manual](http://www.learningace.com/doc/1930968/c158a999ade262112ff5748f23dbcb60/ltc-21-manual)

<a name="noteAttoCube"></a>
##### Note: Atto Cube #####
1. [AttoCube](http://www.attocube.com/) - check existing VI.
1. There are existing [EPICS drivers](https://epics.anl.gov/modules/manufacturer.php#attocube) for attocube devices.

<a name="noteHeliumGauge"></a>
##### Note: Helium Gauge #####
1. ISIS Helium Gauge  - check existing VI.


## SXD Notes ##
SXD has the following specialist panels/systems:
1. SXD Atto Cube
   * see [see Atto Cube note](#noteAttoCube)
1. SXD Jaws (Linmot)
   * See `C:\LabVIEW Modules\Instruments\SXD\SXD Jaws\Screens`
1. SXD Centre Stick (PM600)
   * See `C:\LabVIEW Modules\Instruments\SXD\SXD Centre Stick`
1. SXD Compact Focussing Device (PM600)
   * See `C:\LabVIEW Modules\Instruments\SXD\SXD Compact Focusing Device`
1. SXD Furnace (PM600)
   * This implies that a Furnace is in use - check that it can be controlled via a Eurotherm.
   * See `C:\LabVIEW Modules\Instruments\SXD\SXD Furnace`
1. SXD CCR (PM600)
1. SXD PE CCR (PM600)
   * These two items imply that CCRs are in use - check that they can be controlled via a Eurotherm.
   * See `C:\LabVIEW Modules\Instruments\SXD\SXD CCR` and `C:\LabVIEW Modules\Instruments\SXD\SXD PE CCR`
1. SXD Keithley Source (Keithley 2410)
   * See `C:\LabVIEW Modules\Instruments\SXD\SXD Keithley Source`
1. Parma Sample Changer (PM600)
    * Is the the SXD Foil Changer?  See `C:\LabVIEW Modules\Instruments\SXD\SXD Foil Changer`
    * What about `C:\LabVIEW Modules\Parma Sample Changer` and `C:\LabVIEW Modules\Parma Sample Changer (Axis 2)`?

SXD has the following devices under motion control:
1. goniometer
1. XYZ stage

## SXD SECI Configs ##
Document information about SXD SECI configs here.

Configuration Name                     | Sub-Configurations                                 | Last Accessed | Required |
---------------------------------------|----------------------------------------------------|---------------|----------|
SXD_place_holder1.conf                 | -                                                  | dd/mm/yyyy    | -        |
SXD_place_holder2.conf                 | -                                                  | dd/mm/yyyy    | -        |

## SXD Genie Scripts ##
Similarly, Document information about SXD SECI Genie scripts here.
