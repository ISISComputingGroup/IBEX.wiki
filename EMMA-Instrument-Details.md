This page collects information that will be useful for the implementation of the IBEX control system on EMMA.
## Background & Timeline ##
EMMA is an instrument at ISIS, on TS1 and used primarily for test purposes. The primary users of EMMA are the sample environment team and the detector team.  There appears to be no web pages (or other material) describing the background to the instrument.

## Control System ##
EMMA will migrate from the SECI control system to the IBEX control system in summer 2017.

## EMMA Equipment ##
The equipment listed below is used on EMMA. Please add new information (e.g. new items of equipment, new notes, information about drivers, etc. to this table).

Manufacturer | Model | Type | Connection | Driver | Notes |
------------ | ------------- | ------------- | ------------- | ------------- | -------------------------------------------
ISIS | DAE 2 & 3 | Detector Electronics | Ethernet | | [see DAE note](#noteDAE)
ISIS |  | Monitors |  |  | [see DAE note](#noteDAE)
ISIS | Mk2 Chopper | Chopper | RS-232 |  | [see Chopper note](#noteChopper)
SKF |  | Fermi Chopper | RS-232 |  | [see FermiChopper note](#noteFermiChopper)
GALIL | [DMC2280](http://www.galilmc.com/products/dmc-22x0.php) | Motion Controller | Ethernet | [EPICS](http://www.aps.anl.gov/epics/modules/manufacturer.php#Galil%20Motion%20Control) | [see Galil note](#noteGalil)
??? |  | 1 x 4-blade jaws |  |  | Blades driven by Galils.  [see Jaws note](#noteJaws)
ISIS | ??? | ISIS Vacuum System |  |  |[see Vacuum System note](#noteVacuum)
ISIS |  | YZ Table | [see Galil note](#noteGalil) |  | [see YZ Table note](#noteYZTable)
ISIS |  | Rotation Stage | [see Galil note](#noteGalil) |  | [see RotationStage note](#noteRotationStage)
[CAEN](http://www.caen.it/csite/HomePage.jsp) | HT | Detector HV Control | Ethernet | #214 |[see CAEN HT note](#noteCAENHT)
[CAEN](http://www.caen.it/csite/HomePage.jsp) |   | Digitiser | Ethernet |  |[see CAEN Digitiser note](#noteCAENDigitiser)
Acqiris |  | Digitiser | RS-232 | | [see Acqiris Digitiser note](#noteAcqirisDigitiser)
NI |  | Digitiser | RS-232 | | [see NI Digitiser note](#noteNIDigitiser)
[Tektronix](http://www.tek.com/oscilloscope#all) |  | Oscilloscope | Ethernet | |[see Tektronix note](#noteTektronix)

<a name="noteDAE"></a>
##### Note: DAE #####
Main Detector banks + fixed monitors.
EMMA has 4 monitors:

1. Monitor 1: stationary; located after the T0 chopper
1. Monitor 2: stationary; located after the Fermi chopper
1. Monitor 3: stationary; located between the jaws and the Y-Z table
1. Monitor 4: currently stationary, but would like it to be moveable in future; located after the rotation stage

<a name="noteChopper"></a>
##### Note: Choppers #####
One T0 chopper.<br>
Chopper is ISIS Mk2 choppers.  Mk2 choppers have a serial interface (not Ethernet like Mk3).

<a name="noteFermiChopper"></a>
##### Note: Fermi Chopper #####
One Fermi chopper.<br>
Fermi Chopper is an SKF chopper.

<a name="noteJaws"></a>
##### Note: Jaws #####
EMMA has one four-blade set of jaws.  All blades driven by motors connected to Galil controllers.

<a name="noteVacuum"></a>
##### Note: Vacuum System #####
The vacuum system on EMMA is currently (06/03/2017) not operational.

<a name="noteYZTable"></a>
##### Note: Y-Z Table #####
Driven by Galil controlled motors.<br>
See [see Galil note](#noteGalil)

<a name="noteRotationStage"></a>
##### Note: Rotation Stage #####
Driven by Galil controlled motors.<br>
See [see Galil note](#noteGalil)

<a name="noteCAENHT"></a>
##### Note: CAEN HT #####
For the future - it's on the wish list.

<a name="noteCAENDigitiser"></a>
##### Note: CAEN Digitiser #####
For the future - it's on the wish list.

<a name="noteAcqirisDigitiser"></a>
##### Note: Acqiris Digitiser #####
For the future - it's on the wish list.

<a name="noteNIDigitiser"></a>
##### Note: NI Digitiser #####
For the future - it's on the wish list.

<a name="noteTektronix"></a>
##### Note: Tektronix #####
For the future - it's on the wish list.

## GEM SECI Configs ##
Document information about GEM SECI configs here.

Configuration Name                                        | Sub-Configurations                                             | Last Accessed | Required |
----------------------------------------------------------|----------------------------------------------------------------|---------------|----------|
gem_heliox.conf                                           | -                                                              | 14/11/2016    | -
gem_sample_changer_matt.conf                              | Choppers                                                       | 20/05/2016    | -
gem_ccr_matt.conf                                         | Choppers                                                       | 28/04/2016    | -
gem_sample_changer_Alex.conf                              | Choppers                                                       | 24/02/2016    | -
gem_lowT_furnace_matt.conf                                | Choppers                                                       | 04/12/2015    | -
gem_kelvinox_matt.conf                                    | -                                                              | 01/10/2015    | -
GEM_CRYOSTAT.conf                                         | Choppers                                                       | 24/07/2015    | -
gem_furnace_matt.conf                                     | Choppers, Furnace Pressure                                     | 15/06/2015    | -
gem_polaris_sample_changer_matt.conf                      | Choppers                                                       | 26/04/2015    | -
gem_furnace_ramp.conf                                     | Furnace Pressure                                               | 03/04/2015    | -
gem_furnace.conf                                          | Furnace Pressure                                               | 02/04/2015    | -
gem_3eurotherms.conf                                      | -                                                              | 20/03/2015    | -
gem_sample_changer.conf                                   | Choppers                                                       | 18/03/2015    | -
GEM_CRYOSTAT_matt.conf                                    | -                                                              | 02/06/2014    | -
gem_ccr.conf                                              | Choppers                                                       | 02/04/2014    | -
gem_8t cryo.conf                                          | GEM_Base, Choppers                                             | 18/12/2013    | -
5 Axis.conf                                               | -                                                              | 20/07/2013    | -
gem_sample_changer_+_3_Eurotherms.conf                    | 3_Eurotherms                                                   | 18/03/2013    | -
gem_tizrcell_matt.conf                                    | -                                                              | 16/10/2012    | -
gem_3eurotherms_pressure.conf                             | -                                                              | 12/10/2012    | -
gem_ambient.conf                                          | -                                                              | 04/10/2011    | -
gem_3eurotherms_baritron.conf                             | -                                                              | 16/04/2011    | -
gem_express.conf                                          | -                                                              | 23/02/2011    | -
gem_gazcell.conf                                          | -                                                              | 16/02/2011    | -
gem_cryo + eurotherm.conf                                 | -                                                              | 15/02/2011    | -
gem_7t cryomagnet.conf                                    | -                                                              | 15/02/2011    | -
Dave.conf                                                 | -                                                              | 15/02/2011    | -
gem_kelvinox.conf                                         | -                                                              | 27/01/2011    | -
gem_cryo + ilm.conf                                       | -                                                              | 27/01/2011    | -
gem_cryo + ilm + SC.conf                                  | -                                                              | 27/01/2011    | -
gem_cryo + heliox.conf                                    | -                                                              | 27/01/2011    | -
gem_8t cryo + rotation.conf                               | -                                                              | 27/01/2011    | -
gem_8t cryo + kelvinox.conf                               | -                                                              | 27/01/2011    | -
gem_10t cryomagnet.conf                                   | -                                                              | 27/01/2011    | -

## GEM Genie Scripts ##
Similarly, Document information about GEM SECI Genie scripts here.

## GEM Notes ##
Add any notes about special items of equipment, setup or conditions on GEM that might impact the deployment and configuration of IBEX.