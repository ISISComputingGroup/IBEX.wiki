This page collects information that will be useful for the implementation of the IBEX control system on EMU.
## Background & Timeline ##
EMU is a new 96-detector muon spin rotation spectrometer which is optimised for zero field and longitudinal field measurements at ISIS, on TS1. The [EMU](https://www.isis.stfc.ac.uk/Pages/EMU.aspx) web page describes the background to the instrument.

## Control System ##
EMU will migrate from the SECI control system to the IBEX control system in MMMMMMMM YYYY.

## EMU Equipment ##
The equipment listed below is used on EMU. Please add new information (e.g. new items of equipment, new notes, information about drivers, etc. to this table).

Manufacturer | Model | Type | Connection | Driver | Notes |
------------ | ------------- | ------------- | ------------- | ------------- | -------------------------------------------
ISIS | DAE 2 | Detector Electronics | Ethernet | | [see DAE note](#noteDAE)
GALIL | [DMC2280](http://www.galilmc.com/products/dmc-22x0.php) | Motion Controller | Ethernet | [EPICS](http://www.aps.anl.gov/epics/modules/manufacturer.php#Galil%20Motion%20Control) | | 
??? |  | 4-blade jaws |  |  | [see Jaws note](#noteJaws)
Eurotherm | Temperature Controller | All models at ISIS | RS-232 | [EPICS](http://www.aps.anl.gov/epics/modules/manufacturer.php#Eurotherm) | [see Eurotherm  note](#noteEurotherm)
Julabo | FP-50 | Water Bath | RS-232 | | [see Water Bath note](#noteWaterBath)
Julabo | FP-52 | Water Bath | RS-232 | | [see Water Bath note](#noteWaterBath)
ICE |  | Oxford ICE Cube | ??? | | [see Oxford ICE Cube note](#note-Oxford-ICE-Cube)
[CAEN](http://www.caen.it/csite/HomePage.jsp) | V895 | Discriminator | ??? | |[see CAEN note](#noteCAEN)
Oxford Instruments | Triton | Dilution Fridge | RS-232 | | [see Oxford Instruments note](#noteOxfordInstruments)
Oxford Instruments | Mercury | Temperature Controller | RS-232 | | [see Oxford Instruments note](#noteOxfordInstruments)
Oxford Instruments |  | Cryogenic Equipment | RS-232 | | [see Oxford Instruments note](#noteOxfordInstruments)
Chell | CCD100 | Pressure Transducer | RS-232 | | [see Chell note](#noteChell)
[Stanford RS](http://www.thinksrs.com/) | DG645 | Delay Generator |  |  | [see Stanford RS note](#noteStanfordRS)
Aeroflex/IFR | 2030 | Signal Generator | RS-232 | | [see Aeroflex note](#note-Aeroflex)


<a name="noteDAE"></a>
##### Note: DAE #####
See multi-detector and single-detector below.

<a name="noteChopper"></a>
##### Note: Choppers #####
EMU has a Mk3 chopper.<br>

<a name="noteJaws"></a>
##### Note: Jaws #####
Provide information about EMU jaws.

<a name="noteEurotherm"></a>
##### Note: Eurotherm #####
[Eurotherms](http://www.facilities.rl.ac.uk/isis/computing/ICPdiscussions/EMU/EMU_Eurotherms.jpg) are used to control temperature Orange Cryostat, CCR and Furnace devices.

<a name="noteWaterBath"></a>
##### Note: Water Baths #####
EMU uses Julabo water baths
1. Julabo (which model(s)?)

<a name="noteNeocera"></a>
##### Note: Neocera #####
Low temperature experiments?[Neocera LTC-21 Manual](http://www.learningace.com/doc/1930968/c158a999ade262112ff5748f23dbcb60/ltc-21-manual)

<a name="note-Oxford-ICE-Cube"></a>
##### Note: Oxford ICE Cube #####
What is the Oxford ICE Cube ?

<a name="noteCAEN"></a>
##### Note: CAEN #####
The [CAEN V895](http://www.caen.it/csite/CaenProd.jsp?parent=11&idmod=49) is a 16-channel Leading Edge Discriminator.

<a name="noteOxfordInstruments"></a>
##### Note: Oxford Instruments #####

1. Dilution fridge: [models](https://www.isis.stfc.ac.uk/Pages/Dilution-Refrigerators.aspx) to be determined.
   * Triton LabVIEW Driver : C:\LabVIEW Modules\Drivers\Triton
   * Triton Documentation : C:\LabVIEW Modules\Drivers\Triton\Documentation
   * See also [#2915](https://github.com/ISISComputingGroup/IBEX/issues/2915)
1. Blue Cryostat: [models](https://www.isis.stfc.ac.uk/Pages/Oxford-Variox-Cryostats.aspx) to be determined.

<a name="noteChell"></a>
##### Note: Chell #####
Experiments requiring pressure transducer. [Chell CCD100](http://www.chell.co.uk/product_details/flow-products/chell-ccd100)

<a name="noteStanfordRS"></a>
##### Note: Stanford RS #####

1. [Stanford DG645 Digital Delay Generator](http://www.thinksrs.com/products/dg645.html)

<a name="note-Aeroflex"></a>
##### Note: Aeroflex/IFR #####
Aeroflex has been through a complicated series of sales in recent years.  The [Aeroflex manuals](https://avcomm.viavisolutions.com/component/edocman/2030-manuals) are probably a good place to start, along with any existing VIs.  See also [IFR 2023A](https://www.atecorp.com/products/ifr/2023a).

There appears to be no driver for the Aeroflex 2023A in `C:\LabVIEW Modules\`.  However, there is a driver for an Aeroflex 2030 in `C:\LabVIEW Modules\Drivers\Aeroflex 2030`.

## EMU SECI Configs ##
Document information about EMU SECI configs here.

Configuration Name                     | Sub-Configurations                                 | Last Accessed | Required |
---------------------------------------|----------------------------------------------------|---------------|----------|
EMU_place_holder1.conf             | -                                                  | dd/mm/yyyy    | -        |
EMU_place_holder2.conf             | -                                                  | dd/mm/yyyy    | -        |

## EMU Genie Scripts ##
Similarly, Document information about EMU SECI Genie scripts here.

## EMU Notes ##
EMU has the following specialist panels:
1. MUSR RF Kit
1. EMU Traverse field supply
1. EMU Steering Magnet
1. HIFI Metrolab PT2025 (NMR Readout)
1. MUON Zero Field Controller
1. MUON Magnets Danfysik
1. MUON FrontEnd Control
1. MUON FrontEnd Magnet Monitoring
1. MUON Jaws

EMU also has the following system:
1. MUON Script (generator)
