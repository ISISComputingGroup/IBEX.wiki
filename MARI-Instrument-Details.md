This page collects information that will be useful for the implementation of the IBEX control system on MARI.

## Background & Timeline ##
MARI is a chopper spectrometer on TS1 at ISIS. The [MARI](https://www.isis.stfc.ac.uk/Pages/mari.aspx) web page describes the background to the instrument.

## Control System ##
MARI will migrate from the SECI control system to the IBEX control system.

## MARI Equipment ##
The equipment listed below is used on MARI. Please add new information (e.g. new items of equipment, new notes, information about drivers, etc. to this table).

Manufacturer | Model | Type | Connection | Driver | Notes |
------------ | ------------- | ------------- | ------------- | ------------- | -------------------------------------------
ISIS | DAE 2 | Detector Electronics | Ethernet | | [see DAE note](#noteDAE)
ISIS | MK3| T0 Chopper | N/C |  | [see T0 Chopper note](#noteT0Chopper) |
ISIS | MK3 | Disk Chopper | Ethernet | EPICS | [see Disk Chopper note](#noteDiskChopper) |
FZJ | Analogue Drive | Fermi Chopper | RS232 | EPICS | [see Fermi Chopper note](#noteFermiChopper) |
[Pfeiffer](http://www.pfeiffer-vacuum.com/products/measurement/container.action) | TPG300 | ISIS Vacuum System | RS232 | [#216](https://github.com/ISISComputingGroup/IBEX/issues/216) |[see Pfeiffer note](#notePfeiffer)
Eurotherm | Temperature Controller | All models at ISIS | RS-232 | [EPICS](http://www.aps.anl.gov/epics/modules/manufacturer.php#Eurotherm) | [see Eurotherm  note](#noteEurotherm)
Oxford Instruments | Dilution Fridge | Cryogenic System | RS-232 | | [see Oxford Instruments note](#noteOxfordInstruments)
Oxford Instruments | Blue Cryostat | Cryogenic System | RS-232 | [EPICS](http://www.aps.anl.gov/epics/modules/manufacturer.php#Oxford%20Instruments) | [see Oxford Instruments note](#noteOxfordInstruments)
Oxford Instruments | Triton | Cryogen-Free Dilution Fridge | Ethernet | | [see Oxford Instruments note](#noteOxfordInstruments)
McLennan | PM600 | Motion Controller | RS-232 | [EPICS](http://www.aps.anl.gov/epics/modules/manufacturer.php#McLennan%20Servo%20Supplies) | [see McLennan note](#noteMcLennan)
ISIS| | Transmission Monitor | via McLennan | | [see Transmission Monitor note](#noteTransmissionMonitor)
Neocera | LTC-21 | Temperature Controller | RS-232 | [#1828](https://github.com/ISISComputingGroup/IBEX/issues/1828) | [see Neocera note](#noteNeocera)
ISIS | One-Off | Cryogenic Sample Changer | ENET & RS232 | | [see Sample Changer note](#noteSampleChanger)

<a name="noteDAE"></a>
##### Note: DAE #####
Main Detector banks + several fixed monitors.

<a name="noteT0Chopper"></a>
##### Note: MARI T0 Chopper #####
T0 chopper is generally operated in read-only mode (i.e. visiting scientists should **_never_** change its settings).<br>
T0 is an ISIS MK3 chopper.

<a name="noteDiskChopper"></a>
##### Note: MARI Disk Chopper #####
This will be a double-disc chopper, so two channels.  User needs the ability to change speed & phase settings.<br>
Disk Chopper is an ISIS MK3 chopper.

<a name="noteFermiChopper"></a>
##### Note: MARI Fermi Chopper #####
The fermi chopper is a Jülich model (FZJ - Forschungszentrum Jülich) - custom built for ISIS (therefore unique, although very similar to models installed on MAPS and MERLIN).  A copy of the communications manual (PDF) is [here](http://www.facilities.rl.ac.uk/isis/computing/ICPdiscussions/MERLIN/Fermi%20Chopper%20Communications%20Protocol.pdf) and the operating manual [here](http://www.facilities.rl.ac.uk/isis/computing/ICPdiscussions/MERLIN/Fermi%20Chopper%20Operating%20Manual.pdf).<br>
The control program will need to include various safety-critical condition monitoring routines (e.g. overspeed, bearing voltage out-of-range).  There are some aspects of the control system which are specific to MARI and will need to be incorporated into the IOC.  Ideally, they would be modular (e.g. macro, configuration file) so that the main program would be compatible between the three systems (MERLIN, MAPS, MARI).<br>
David Keymer wrote the original VIs, which are a useful reference.<br>
The Fermi chopper on MARI is primarily controlled via scripts.  Scripts are used to calculate the frequency & phase, based on the energy (longer-term this calculation could be folded into IOC).  The OPI should merely display the frequency & phase, not allow the user to change them. <br>
Ideally, the Fermi Chopper should have a hierarchy of OPIs - at least, Simple UI (user) & Complex UI (manager).  The current VI has too many details on it - instrument scientists would like to hide these.  Talk with the instrument scientist about what is important when we design the IOC & OPI(s). <br>

<a name="notePfeiffer"></a>
##### Note: Pfeiffer #####
[Model TPG 300](https://www.pfeiffer-vacuum.com/en/products/measurement/modulline/controllers/?detailPdoId=3407), used for vacuum system read-back.  May actually be read back via PLC.

<a name="noteEurotherm"></a>
##### Note: Eurotherm #####
Eurotherms are in use on MARI.  Used to control temperature of all top-loading CCRs, Orange cryostats, heaters and furnaces.

<a name="noteOxfordInstruments"></a>
##### Note: Oxford Instruments #####

1. Dilution fridge: [models](http://www.isis.stfc.ac.uk/sample-environment/low-temperature/dilution-refrigerators/dilution-refrigerators8825.html) to be determined.
2. Blue Cryostat: [models](http://www.isis.stfc.ac.uk/sample-environment/low-temperature/cryostats/cryostats8445.html) to be determined.
3. Triton: Cryogen-Free Dilution Fridge

<a name="noteMcLennan"></a>
##### Note: McLennan #####
Controls the transmission monitor, rotation stage and CCR.

<a name="noteTransmissionMonitor"></a>
##### Note: Transmission Monitor #####
A transmission monitor is mounted on a single axis motion stage and is controlled by a Mclennan PM600.

<a name="noteNeocera"></a>
##### Note: Neocera #####
Neocera is used only occasionally.  [Neocera LTC-21 Manual](http://www.learningace.com/doc/1930968/c158a999ade262112ff5748f23dbcb60/ltc-21-manual)

<a name="noteSampleChanger"></a>
##### Note: Sample Changer #####
This is a single-axis cryogenic sample changer with up to 4 positions (sample cans).  At the time of writing, this is in a very early design stage with the hope of delivering the device for the February 2019 cycle.  The motion control part will most likely be a Beckhoff if funds allow, and a Mclennan otherwise.  The temperature control will be handled by a Eurotherm.
[Link to project details](http://www.facilities.rl.ac.uk/isis/projects/_layouts/listform.aspx?PageType=4&ListId={EB0AB6DD-0B50-4DBD-8C95-E45C95069C26}&ID=541&ContentTypeID=0x01000DF6FB717D3FBD47809FF94DE29BBBC4)
[Link to project plan](https://tasks.office.com/stfc365.onmicrosoft.com/en-US/Home/PlanViews/8bdu_4UTBUeZwF_PB8SLIpYAESGr)

## MARI SECI Configs ##
MARI has a number of SECI configurations, which need to be migrated.

## MARI Genie Scripts ##
Critical OpenGenie scripts for initialisation and focussing.

MARI has a number of instrument specific Genie scripts. These need to be migrated to genie_python.

## MARI Notes ##
1. MARI has a custom script generator.
