This page collects information that will be useful for the implementation of the new control system on CHIPR.
## Background & Timeline ##
CHIPIR is a neutron instrument dedicated to the irradiation of microelectronics with atmospheric-like neutrons, on TS2. The [CHIPIR](https://www.isis.stfc.ac.uk/Pages/Chipir.aspx) web page describes the background to the instrument.

It was originally intended that IBEX should be piloted on CHIPIR, but commissioning of the instrument has taken longer than expected and, therefore, this idea has been shelved.  Nevertheless, there is no reason why IBEX cannot be installed on CHIPIR at some future date.

## Control System ##
CHIPIR currently uses the SECI control system.  It will migrate to the IBEX control system at a convenient date (yet to be decided).

## CHIPIR Equipment ##
The equipment listed below is used on CHIPIR. Please add new information (e.g. new items of equipment, new notes, information about drivers, etc. to this table).

Manufacturer | Model | Type | Connection | Driver | Notes |
------------ | ------------- | ------------- | ------------- | ------------- | -------------------------------------------
GALIL | [DMC2280](http://www.galilmc.com/products/dmc-22x0.php) | Motion Controller | Ethernet | [EPICS](http://www.aps.anl.gov/epics/modules/manufacturer.php#Galil%20Motion%20Control) | [see Galil note](#noteGalil)
[HAMEG](https://www.rohde-schwarz.com/general_information/hameg/rohde-schwarz-company_230166.html) | HM8123 | Gated Counter |  | #109, #110, #117 | [see HAMEG note](#noteHAMEG)
[AGILENT](http://www.home.agilent.com/agilent/home.jspx?cc=GB&lc=eng) | E3613A | PSU |  |  | [see Agilent note](#noteAgilent)
[AGILENT](http://www.home.agilent.com/agilent/home.jspx?cc=GB&lc=eng) | 33220A | Function Generator |  | [EPICS](http://www.aps.anl.gov/epics/modules/manufacturer.php#Agilent), #102, #111, #118 | [see Agilent note](#noteAgilent)
[AGILENT](http://www.home.agilent.com/agilent/home.jspx?cc=GB&lc=eng) | 53220A | Counter |  | #103, #112, #119 | [see Agilent note](#noteAgilent)
[TEKTRONIX](http://www.tek.com/digital-multimeter) | DMM4040 | Multimeter |  | #120 | [see Tektronix note](#noteTektronix)
[TEKTRONIX](http://www.tek.com/digital-multimeter) | DMM4050 | Multimeter |  | #121 | [see Tektronix note](#noteTektronix)
[Stanford RS](http://www.thinksrs.com/) | PS350 | PSU |  | #122 | [see Stanford RS note](#noteStanfordRS)
[Stanford RS](http://www.thinksrs.com/) | SR400 | Photon Counter |  | #123 | [see Stanford RS note](#noteStanfordRS)
ISIS |  | Filter Set | [see Galil note](#noteGalil) |  | [see Filter Set note](#noteFilterSet)
ISIS |  | Collimator | [see Galil note](#noteGalil) |  | [see Collimator note](#noteCollimator)
ISIS |  | XYZ Table | [see Galil note](#noteGalil) |  | [see XYZ Table note](#noteXYZTable)
ISIS |  | Pre-sample Table | [see Galil note](#noteGalil) |  | [see Pre-sample Table note](#notePreSampleTable)
[ORTEC](http://www.ortec-online.com) | [Easy-NIM 928](http://www.ortec-online.com/Solutions/928-EASY-NIM.aspx) | MCA |  |  | [see ORTEC note](#noteOrtec)
[SuperLogics](https://www.superlogics.com) | 8017 series | Data Acquisition |  |  | [see SuperLogics note](#noteSuperLogics)
TBD  |  | Camera |  |  | [see Camera note](#noteCamera)

<a name="noteGalil"></a>
##### Note: Galil #####
Model: [DMC2280](http://www.galilmc.com/products/dmc-22x0.php)

<a name="noteFilterSet"></a>
##### Note: Filter Set #####
Driven by Galil controlled motor.<br>
See [see Galil note](#noteGalil)

<a name="noteCollimator"></a>
##### Note: Collimator #####
Driven by Galil controlled motor.<br>
See [see Galil note](#noteGalil)

<a name="noteXYZTable"></a>
##### Note: XYZ Table #####
Driven by Galil controlled motor.<br>
See [see Galil note](#noteGalil)

<a name="notePreSampleTable"></a>
##### Note: Pre-sample Table #####
Driven by Galil controlled motor.<br>
See [see Galil note](#noteGalil)

<a name="noteHAMEG"></a>
##### Note: HAMEG #####
[HAMEG](https://www.rohde-schwarz.com/general_information/hameg/rohde-schwarz-company_230166.html) has now been acquired by [Rohde & Schwarz](https://www.rohde-schwarz.com).<br>
[HM8123 Universal Counter](https://www.rohde-schwarz.com/product/hm8123-productstartpage_63493-44102.html)

<a name="noteAgilent"></a>
##### Note: Agilent #####
Agilent has spun-off its electronic measurement business, which now trades as [Keysight Technologies](http://www.keysight.com/main/home.jspx?cc=GB&lc=eng).<br>

1. [E3613A power supply](http://www.keysight.com/en/pd-838240-pn-E3610A/30w-power-supply-8v-3a-or-15v-2a?cc=GB&lc=eng&lsrch=true&searchT=E3613A) is now discontinued.
1. [33220A function generator](http://www.keysight.com/en/pd-127539-pn-33220A/function-arbitrary-waveform-generator-20-mhz?cc=GB&lc=eng&lsrch=true&searchT=33220A) will be discontinued from 01/12/2016.
1. [53220A counter](http://www.keysight.com/en/pd-1893411-pn-53220A/350-mhz-universal-frequency-counter-timer-12-digits-s-100-ps?nid=-33609.959903.00&cc=GB&lc=eng).

<a name="noteTektronix"></a>
##### Note: Tektronix #####
[4000 series digital multimeters](http://uk.tek.com/tektronix-and-keithley-digital-multimeter/4000-series-5%C2%BD-and-6%C2%BD-digit-multimeters)

<a name="noteStanfordRS"></a>
##### Note: Stanford RS #####

1. [PS300 series high-voltage power supplies](http://www.thinksrs.com/products/PS300.htm)
2. [SR400 series photon counters](http://www.thinksrs.com/products/SR400.htm)

<a name="noteOrtec"></a>
##### Note: ORTEC Easy-NIM 928 #####
1. [High Performance, Multi-Function Nuclear MCA/Counter/Timer/Rate Meter](https://www.ortec-online.com/products/electronics/multichannel-analyzers-mca/basic-analog/928).

<a name="noteSuperLogics"></a>
##### Note: SuperLogics #####
1. [8017/18/19 series - 8 Channel Analog Input Module, 16-Bit A/D Converter](https://www.superlogics.com/data-acquisition-99/data-acq-analog-input/analog-input-rs485/8017.html).<br>
Copy of manual for [8017/18/19 series](http://www.facilities.rl.ac.uk/isis/computing/ICPdiscussions/Chipir/Manuals%20for%20Equipment/Superlogics_8019R.pdf).

<a name="noteCamera"></a>
##### Note: Camera #####
Not required for day 1. Open to suggestions.


