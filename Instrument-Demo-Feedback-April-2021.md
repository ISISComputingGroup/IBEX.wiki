Following release [7.4.0](https://github.com/ISISComputingGroup/IBEX/blob/master/release_notes/Release-Notes-v7.4.0.md). Demos were only given to those instruments that had the release.

## Crystallography, Excitations, and Molecular Spectroscopy
Present: IMAT (WK, AF, GB) and Exp Controls (FA, DK, CMS)

* Highlighted and demoed new features of interest, right click block add from OPI was of great interest, along with server status indicator.
* WK asked whether or not the previous Windows7 camera PC could be kept as a backup machine.  CMS will check status and add to extended support list if not already present.
* WK asked about hiding blocks in groups.  FA mentioned Muon group use this feature frequently and explained procedure.
* WK asked if a detector "live view" could be used to show the output from the camera.  FA suggested that this is possible.
* CMS will follow up on TopCat data archiving issue and zip files as these don't always get ingested (GB reported large number of files missing)

## SANS

Present: Larmor (GS, DH, RD), LOQ (SK), ZOOM (DAV, JD), SANS2D (SR, NM, LC) and Exp Controls (DO, SJ)

New SANS sample changer was demoed see [ticket](https://github.com/ISISComputingGroup/IBEX/issues/5719). Feedback was generally positive. There was a couple of additional requests:
* Be able to set x/y positions in the OPI see [ticket](https://github.com/ISISComputingGroup/IBEX/issues/6414)
* RD highlighted to make sure that when it was deployed to LARMOR any PVs in the synoptic were still correctly connected - [ticket](https://github.com/ISISComputingGroup/IBEX/issues/6427)

Release notes for 7.4.0, 7.3.0, 7.2.1 and 7.2.0 were shown, with a number of features highlighted. They produced a couple of requests:
* RD asked us to check if the scan library worked with simulation mode [ticket](https://github.com/ISISComputingGroup/IBEX/issues/6426)
* SR asked if we can make sure the SANS2D guides are referred to as `guides` and not `waveguides` throughout IBEX [ticket](https://github.com/ISISComputingGroup/IBEX/issues/6428)

Further discussion
* There were various discussions on how arrays are handled by IBEX. [ticket](https://github.com/ISISComputingGroup/IBEX/issues/6429) has been created to nail down requirements for this
* DAV asked if the HTS magnet will be ready for ZOOM. Assured him that testing on POLREF was going well and that the IOC should work for both instruments
* SANS group are interested in the script generator

## Reflectometry

Present: INTER (BW, MS) SURF (MC), CRISP/POLREF (CK), Exp Control (TL, JH)

Demoed various new features in reflectometry in 7.4.0
- no questions when demoing 

Mentioned general ibex client fixes
- boy console
- server status indicator

- genie python throwing exceptions (PR 310 on GP) does not change default behaviour

Script generator - not using yet? 

- log plotter no longer averaging 
- adding block for pv in opis 
- slit scan feature from SECI 

Feedback 
nothing to report 

Went through SNAG list 

SM scan (#98)- some testing next week so would be ideal if its ready for next week but if necessary we can do it in the later half of the cycle -may/june time? after second maintenance day 
- would be less time to fix it if not working if we do it for the second week 
#97&96 - for the long shutdown possibly 
#95 - slit gaps and centres autosaving - you can lose the slit centre if it crashes - not critical for this cycle for polref
- needs investigation as it occasionally happens and will lose the alignment of the slits when on limits 
- could use autosave for this which sounds right to the scientists
#93 - not done yet for AFG3021B, doesn't need to be done for cycle as they are using SECI for most of the cycle
#91 - waiting on scientist (first thing next week they are going to set the motors) 
#90 - VI testing for HTS magnet - need serial number
#89 done 
#88 long shutdown job 
#87 cant reproduce yet 
#86 done 
#85 done 
#84 in progress 
#83 not sure, we got somewhere with it but cant remember - try and reproduce after cycle

Becky asked whether we had executed the script to set minimum motor speed?
- will have a look on INTER to see 

## Muons

Present: EMU (AH, KY, SC) and Exp control (JH, JK) 
* Background plot fixes were demoed
* Danfysik slew rate was Demoed - a ticket with several requested changes came out out of this, such as OPI changes (#6416)
* Went through release notes from 7.2.0 to 7.4.0 - they had a look beforehand and weren't happy they couldn't easily find what things would affect their instrument. A ticket for discussing this has been created (#6419)
* Script generator was also demoed:
 * they would like to be able estimate based on count rate but there is a ticket for this already (#6382) 
 * either everything should be called "line" or "action" but the column name should match up with the buttons (#6434)

Further discussion
* EMU were not happy about us removing the ICE fridge IOC from their instrument
* the ICE fridge device screen remained so #6418 and #6417 were created to delete it from any other instruments and also to include device screens in the configchecker tests
* EMU were uncertain about the zero field system changes as they were not detailed in the release notes - we said to them that the same defaults were used so functionality would not change

## Support Groups
Present: Soft Mat (AC), Ops (JN, SP), PSUs (AB), Motion (SCooper, SCox),  ExptCtrls (DO, DK)

Release notes for 7.4.0, 7.3.0 and 7.2.0 were shown, highlighting features relevant to those present.  Log plotting bug-fix, server status, "adding block from OPI" demonstrated.  No questions relating to IBEX were asked.

Updates from attendees:

AC:
* HTS magnet system currently on POLREF has a KEPCO PSU stuck in remote mode.  Asked whether or not this has been fixed.  DO assured in progress, see [ticket](https://github.com/ISISComputingGroup/IBEX/issues/6420)

JN:
* SMC100 will be used on POLREF this cycle.
* MERLIN's sample-changer will be used on LET this cycle. See [ticket](https://github.com/ISISComputingGroup/IBEX/issues/6439)
* Pressure & Furnace section have ordered ~30 Chell CCD100 devices with "serial over USB-C" connectors.  JN wiring them, but suggested we contact CG for further information. [ticket](https://github.com/ISISComputingGroup/IBEX/issues/6440)
* Asked about our work on FMR system.  Wondered whether we'd written drivers for specific items of equipment.  DK explained that GS's LabVIEW control program had been wrapped with EPICS IOC (with future migrations in mind) so control computer can communicate with it across network.
* LARMOR and POLREF bumpstrip readback via Galil DIO not working at present.  Asked that we remove functionality from IBEX until fixed. [ticket](https://github.com/ISISComputingGroup/IBEX/issues/6436)
* JN requested access to RIKENFE machine to enable testing of magnet PSU interlocks - subsequently chased and confirmed that RIKENFE is available