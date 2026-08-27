# Previous sprints/releases

## Group B - Summer 2025
### Group B Timetable - August 2025 Deploy
Feedback from this demos is collated below, along with links to relevant tickets.

Group and Instruments                                                | IBEX Demo Team | Date/Time            | Feedback
---------------------------------------------------------------------------- | ------ | ---------------------|--------------
Disordered Materials: NIMROD, SANDALS                                        | DK/IG  | 10/9 - 1500| [Link](#disordered-materials) |   
Excitations: ALF, LET, MAPS, MARI, MERLIN                                    | KB/LC  | 2/9 - 1045 | [Link](#excitations) |       
Industry and Irradiation: CHIPIR                                             | JH/GR  | 1/9 - 0930 | [Link](#industry-and-irradiation) |
Molecular Spectroscopy: OSIRIS, IRIS, IRIS_SETUP, TOSCA, VESUVIO             | TW/DM  | 1/9 - 1045 | [Link](#molecular-spectroscopy) | 
Muons: ARGUS, CHRONUS, EMU, HIFI*, MUSR, MUONFE, RIKENFE, HIFI_CRYOMAG, MUX  | FA/SC  | 5/9 - 1500 | [Link](#muons)| 
Support Systems: SELAB, SELAB2, SOFTMAT, DCLAB, DETMON                       | LJ/CMS | 3/9 - 1600 | No Attendees |



Rather than inviting all scientists to the end of sprint demo, a couple of developers will now be demonstrating IBEX to each instrument group separately at a time convenient to them. Such demos will occur in the weeks following an end of sprint and can be tailored for particular instrument interests.

Instrument scientist details for the various groups can be found [here](https://www.facilities.rl.ac.uk/isis/computing/instruments/Instrument%20Documents/Instrument%20Demo%20Contacts.xlsx) if they are not listed then look them up [here](https://www.isis.stfc.ac.uk/Pages/Instrument-Scientists.aspx) and support groups [here](https://stfc365.sharepoint.com/:w:/r/sites/IBEX/_layouts/15/Doc.aspx?sourcedoc=%7B1EC5059B-C1CB-46E2-A420-C96707E4C2B4%7D&file=Support%20Contacts.docx&action=default&mobileredirect=true).
  
Sprint demos will:

- Illustrate the changes made to IBEX during a sprint to instrument scientists
- Get feedback on these changes 
- Encourage instrument scientists to share experiences with IBEX, positive and negative, with the IBEX team

There should be two people on each team. Everybody who is part of the IBEX project should always be involved in at least one demo. (See [Dev Wiki](https://isiscomputinggroup.github.io/ibex_developers_manual/processes/meetings_with_scientists/Regular-Demos-of-IBEX-to-Scientists) for more details)

### Feedback

#### Industry and Irradiation
- CHIPIR would like to know about when their Galils go down. We did https://github.com/ISISComputingGroup/IBEX/issues/8524 for exactly this issue, but could add the power check to their dashboard to tell them (https://github.com/orgs/ISISComputingGroup/projects/17/views/4?pane=issue&itemId=126785103)
- CHIPIR may want to be able to get a few bits of information out as a string or similar so they can log from another machine. They will get back to us with concrete requirements but we may be able to add a REST API call to the web dashboard to show block values as JSON or something. 

#### Molecular Spectroscopy
- Motion Controls: Motion controls are interlocked and cannot run until they’re released – TW suggests to make sure the scripts are loaded, and it should pass pyright.
- Start-up Speed: Reduce worry (talking about the loading time for server and change in configurations). TW notes that this should be a once a cycle thing. One scientist pointed out it is taking around a minute for the synoptic to update.
- IBEX Close Window: a pop up was requested to prevent users from exiting IBEX during a run, this pop up should be clear and state that the run will end if they close the application.
- IBEX Crashing: While loading the graph in logplotter, IBEX crashed but was okay after a reboot. TW suggests that if this was to occur again, please report this issue to Experiment Controls as it would be easier to diagnose the issue.
- LOGPLOTTER: Changing time scale will give you an approximation, but after a refresh is required. (Scaling can be misleading).
- Separate Detector (VESUVIO): An additional detector had been purchased and they would like it to be added to IBEX, GR will speak with the group leader regarding prioritising. Captured as [ticket](https://github.com/ISISComputingGroup/IBEX/issues/8852). 

#### Excitations
- Hadn't been aware of the existence of the Moxa View, but had come across and liked it
- There was mention of a camera on ALF, that the GL will discuss with GR
- The other items mentioned (MAPS Jaws, FERMI Lift, SKF Chopper) are already on our list
- There was mention of the rotation stage which can get itself wound up, it was noted that the alarms latching work should mitigate this
- They are introducting a new mode of working, where they continuously rotate a crystal and want to measure the events, but they were finding the time it takes, especially with a cget() were a little long and they asked if anything could be done to mitigate that. We suggested that they get added to the bluesky list (as the use case sounded like a scan to those present), but that the improvements made to cget should help mitigate things in the short term.

#### Disordered Materials
- Script checking is now slower, or appears so.  Mentioned twice in meeting.
- DAE test clock warning is much appreciated as OA has made that mistake previously.
- SANDALS: would like chopper temperatures from condition monitoring system to be made available in IBEX.  DK aware and will follow up.
- New instrument WebDashboard: blocks expand to full width which makes it difficult to read on large monitors.  Would rather have fixed maximum width.  Existing ticket [here](https://github.com/ISISComputingGroup/WebDashboard/issues/181)
- Group has no awkward SE equipment, so no future requests.
- NIMROD: Would like detector environment monitors to be installed, or if they are already, read by IBEX.  JD in DSG is contact, device models are 'DAEMON'.
- NIMROD: Request to integrate new neutron camera.  Existing ticket [here](https://github.com/ISISComputingGroup/IBEX/issues/6095)

### Muons
- Delay on loading scripts with load_script due to type checking;
  - FA will check with Tom W about caching
  - they want to disable it for script generator generated scrips  - they can have a separate load_script command that check for a header and then disabled checking?
- Question on muon tpar editor.  ticket [5081](https://github.com/ISISComputingGroup/IBEX/issues/5081) in review to allow marking as "good" and restore can patch and test on muons
  - they want some way to know if using a non good tpar 
  - maybe show last modification date on gui
  - confirm is it version controlled
  - GR to arrange a meeting on tpar files to reach a final set of agreed requirements we can meet and then call this done
- Riken kicker - Discussion of [8808](https://github.com/ISISComputingGroup/IBEX/issues/8808)
- script server 
  – created [ticket 8826](https://github.com/ISISComputingGroup/IBEX/issues/8826) (bug with buttons being small/overlap on screen for certain sized displays)
  - stop button on script server stops current but not all scripts, does script generator keep sending scripts? Behaviour different to stop on script generator
  - There was a question about loops and unrolling – FA thinks this is that each line is an action and the actions may have loops?
  - From script generator not clear if script server (nicos) not running
  - Issue with multiple scripts running - can loadscript warn if script server running/script in progress?
  - follow up meeting to be arranged by GR for script generator
- HV Caen: FA will install simple view on all muon beam lines. They would be happy with MuSR one for an advanced view, but it needs bit of rework as it uses some horrible db record fanouts

## Group A Timetable - January 2025

Group and Instruments | IBEX Demo Team        | Date/Time            | Feedback
--------------------- | --------------------- | ---------------------|--------------
**Engineering and Imaging**<br>ENGIN-X/IMAT     |DK&DM| 13/2/25 11:00 |The members of IMAT noted that they had an issue when writing a file between two computers. They found a workaround by killing the process in the console. We suggested that they should contact Experimental Controls the next time this issue occurs, to provide greater context and resolve the issue.<br /> <br />Concerns over Windows 11 migrations were raised; however, DK replied that this would not be a concern for another few years.<br /> <br />A request for a link to the latest build of IBEX was made, and DM will email those groups with this information.|
**Reflectometry**<br>CRISP/INTER/OFFSPEC/POLREF/SURF     |JH&JD|12/2/25 13:30|https://github.com/ISISComputingGroup/IBEX/issues/8668 https://github.com/ISISComputingGroup/IBEX/issues/8669 |
**SANS**<br>LARMOR/LOQ/SANS2D/ZOOM     |FA&SC|10/2/25 14:00|No major issues reported. Discussed script checking changes, they raised a question about whether instrument (as opposed to user scripts) had or would need changing which Freddie said he would check and subsequently emailed clarification as well as links to demo slides and examples/video on type checking |
**Crystallography**<br>GEM/HRPD/INES/PEARL/POLARIS/<br>SXD/WISH |LJ&TW| 11/2/25 11:00 | Blocks/OPIs taking a long time to reconnect: pointed out refresh PVs button and right-click refresh in OPI. Longstanding issue. <br /> <br />Mentioned they wanted ability to order blocks. Showed scientists how to use the existing options to order groups by size, and how to move blocks within a group live during the demo. This seemed to mostly satisfy the request, they will come back to us if there are further improvements they would like. <br /><br />Beam status view showing "flat lines" - fixes itself if you swap to 1h and back to 24h. [Issue](https://github.com/ISISComputingGroup/IBEX/issues/8667).<br /><br />SXD would like to use Raman Spectrometer. Same as HRPD's, entirely different from TOSCA's. Raised with KB/GR as this is a bigger task - will get prioritised via usual route involving group leader etc._[[#3354](https://github.com/ISISComputingGroup/IBEX/issues/3354)]_<br /><br />GEM Biologic potentiostat. May already be supported (variant of a model IBEX already supports). Inst. scientist is going to check whether the existing driver works and report back if not. |
**Group A Misc**<br>EMMA/CRYOLAB R80     |With Engineering and Imaging| 13/2/25 11:00 | A request for a link to the latest build of IBEX was made, and DM will email those groups with this information.|
**Muon catch up**<br>All Muon Instruments | KB&GR | 31/1/25 14:30 | With the ease of editing the tpar files concerns relating to using known good files and reverting to specific versions was raised.<br>There are some historic tickets, https://github.com/ISISComputingGroup/IBEX/issues/6669 and https://github.com/ISISComputingGroup/IBEX/issues/5081 KB will add these to lists of things to look between now and the next deploy.<br>EMU and HIFI would both like to start using the HVCAEN system, KB will create a task for this to be looked at in a future shutdown.<br>Script generator changing things on the fly was also brought up as something that is in a confused state.<br>https://github.com/ISISComputingGroup/IBEX/issues/6841 is the ticket detailing what KB thought had been added to allow this to happen and has some instructions for using the system within it. Whilst the layout has changed since this ticket, the Run, Pause, and Stop buttons do all still exist. As KB understands the requirement, this is correct, feedback of what should be different has been requested.|

## Group B Timetable - August 2024 Release

Group and Instruments | IBEX Demo Team        | Date/Time            | Feedback
--------------------- | --------------------- | ---------------------|--------------
**Industrial and Business**<br>CHIPIR(not yet on IBEX)    | N/A |||
**Muons**<br>ARGUS/CHRONUS/EMU/<br>HIFI(not yet on IBEX)/MUSR/<br>MUONFE/RIKENFE    ||||
**Molecular Spectroscopy**<br>OSIRIS/IRIS/TOSCA/VESUVIO     | KB & JD | 12/11/2024 15:30 |4 members of the science group present. Asked for the link to the training slides (will send when sourced). Potential for `potentiostats` in the future, but TBC. Using and liking synoptics, apart from when the block and the synoptic values are out of step with each other. Added a re-requested label, and added to the items for the next PI.|
**Excitations**<br>ALF/LET/MAPS/MARI/MERLIN     |LC & ES| 15/11/2024 15:00 | <ul><li>On MAPS and MARI, the refl tab has appeared, though normally disabled. Could it please be disabled </li><li>They also asked that Script Server and Script Generator tabs could also be hidden from view for simplicity </li><li>There’s a general consensus that alarms are not terribly useful, people tend to ignore them, they don’t give much more information than they could get -- We have enabled alarm latching, you can acknowledge alarms and they will go away, this might be solution. Perhaps better communication on why we have certain alarms, and if there are alarms which would be more useful for them could be created. </li><li>There was interest in queuing scripts together, but also desire to disable script server perspective, possibly meaning that there hasn't been clear enough communication on what the Script Server and Generator can do and its usefulness. |
**Disordered Materials**<br>NIMROD/SANDALS     | DK & IG| 14/11/2024 09:00 | <ul><li>Environment monitoring would be really useful, especially with regard to equipment constraints, avoiding/diagnosing equipment veto interlocks. There may be a request from users at a later stage to implement something.</li><li>On NIMROD it would be nice not to have the pressure alarm when they have to vent for sample changing. Setting a large upper limit could work or disable the alarm permanently. Further discussions are required to firm up requirements and context.</li><li>ZA would like to attend the next training session.</li></ul>|
**Group B Misc**<br>SELAB/SOFTMAT/DCLAB/DETMON     |LJ & GR| 27/11/2024 16:00| <ul><li> Zoom in/Zoom out functionality on spectra plots lacks clarity (possibly size of icons or location of them?)</li><li>[#8583](https://github.com/ISISComputingGroup/IBEX/issues/8583).</li></ul>|


## Version 14.0.1, January 2024

### Enhancements since the last release
[release v14.0.](https://github.com/ISISComputingGroup/IBEX/blob/master/release_notes/Release-Notes-v14.0.0.md)

### Specific questions
* What do you think is the best thing about IBEX?
* What would you most like to change about IBEX?
* Have you been using the script server?
   - If no, why? Highlights of features are in the presentation at https://github.com/ISISComputingGroup/ibex_user_manual/wiki/nicos_changes.ppt, show these to users and ask if they would find these things useful. If so encourage to play with the script server
   - If yes, ask for any feedback
* Do you pay attention to the flashing alarms or log messages? How can we make these more useful? Are there specific alarms that are always on that we need to sort out?


### Group A Timetable - January 2024

Group and Instruments | IBEX Demo Team        | Date/Time            | Feedback
--------------------- | --------------------- | ---------------------|--------------
**Engineering and Imaging**<br>ENGIN-X/IMAT     | DK, ES | Friday 19 April 11:30 | JK, RR, WK, SB present<br>Multiple spectra plots: WK said very useful, JK asked if it could show combined plots<br>MOXA perspective: all said very useful to see which ports are connected/free<br>JK asked how to bring up code-completion box in script console window without '.'<br>PEARL PC disabled tab: JK said could be used in some other OPIs on ENGINX<br>WK & SB interested in script generator and server.  Will wait for further development and training |
**Reflectometry**<br>CRISP/INTER/OFFSPEC/POLREF/SURF     | FA, SC | Thursday 13 June, 11:00 ||
**SANS**<br>LARMOR/LOQ/SANS2D/ZOOM     | KB, IH | Friday 19 April 11:30 | [Link](Feedback-from-release-demo-LARMOR-LOQ-SANS2D-ZOOM-19-04-24) |
**Crystallography**<br>GEM/HRPD/INES/PEARL/POLARIS/<br>SXD(not yet on IBEX)/WISH | LJ, DM | Friday 17 May 15:30 | RS, GP & MG present<br> RS:  Manager mode – Cryostat(?) temperature controller set point currently requires manager mode when changing the set point. RS has stated that Freddie stated this feature could easily be taken out.<br> MG: Someone from muons has stated that the script generator was making a mistake with copies, either getting numbers wrong or the order wrong |
**Group A Misc**<br>EMMA     | DK, ES | Friday 19 April 11:30 <br> With Engineering, Cryolab_R80, SELAB2 | No Show |
**Group A Extras**<br>DETMON | DK, ES | Friday 19 April 11:30 | No Show |

## Group B Timetable - August 2023

Group and Instruments | IBEX Demo Team        | Date/Time            | Feedback
--------------------- | --------------------- | ---------------------|--------------
**Industrial and Business**<br>CHIPIR(not yet on IBEX)    |   N/A                    |                      ||
**Muons**<br>ARGUS/CHRONUS/EMU/<br>HIFI(not yet on IBEX)/MUSR/<br>MUONFE/RIKENFE    |  FA + SC                     |                      ||
**Molecular Spectroscopy**<br>OSIRIS/IRIS/TOSCA/VESUVIO     |   LC + WS                    |    Mon 18/9/23 15:00    | None |
**Excitations**<br>ALF/LET/MAPS/MARI/MERLIN     |    KB + ZK + IH                 | Thu 21/9/2023 10:30   | None - no one was able to attend other than the IBEX team on the day |
**Disordered Materials**<br>NIMROD/SANDALS     |   DK + ES                   | CR11 @ Thu 21/9/2023 11:00  | Lots. Notes elsewhere. |
**Group B Misc**<br>SELAB/SOFTMAT/DCLAB/DETMON     |   TL + DM                   | Thu 21/9/2023 15:00 ||
**Group B Extras**<br>PEARL/INTER     |    With Disordered Materials                   | CR11 @ Thu 21/9/2023 11:00    | Lots. Notes elsewhere. |


### March 2020

Instrument Scientists Team | IBEX Demo Team        | Date/Time            | Feedback
-------------------------- | --------------------- | ---------------------|--------------
**Crystallography**        |                       |                      |
ENGIN-X/IMAT/HRPD          |     John, James       |  02/03 - 15:30 CR11  | [Link](Crystallography-demo-ENGINX-IMAT-HRPD-02-03-2020)
GEM/POLARIS/SANDALS/INES/NIMROD |Tom, Chris MS     |  10/03 - 14:30 G06   | [Link](Crystallography-demo-GEM-POLARIS-SANDALS-INES-NIMROD-10-03-2020)
**Excitations**            |                       |                      |
MAPS/MERLIN/ALF/MARI/LET   |   Dominic, Alistair   |  12/03 - 11:00 CR11  | [Link](https://github.com/ISISComputingGroup/IBEX/wiki/Excitations-demo-(MAPS,-MERLIN,-MARI,-LET,-ALF)-12.03.2020)
**Large Scale Structures** |                       |                      |
LARMOR/ZOOM/LOQ/(SANS2D)   |  Thomas, Chris C      |  03/03 - 14:00 G06   | [Link](https://github.com/ISISComputingGroup/IBEX/wiki/2020-03-03-CRISP,-LARMOR,-ZOOM) | 
**Molecular Spectroscopy** |                       |                      |
IRIS/VESUVIO/TOSCA/OSIRIS  |   Freddie, Bishal     |  05/03- 13:00 CR11   | [Link](https://github.com/ISISComputingGroup/IBEX/wiki/05-03-2020-IRIS-OSIRIS-TOSCA-VESUVIO) |
**Other**                  |                       |                      |
EMMA/MUONFE/RIKENFE        |  Kathryn, Aaron       |  28/02 - 15:00 G06   | [Link](https://github.com/ISISComputingGroup/IBEX/wiki/28-02-2020-EMMA-MUONFE-RIKENFE)
**Support groups**         |                       |                      |
Cryogenics/SELAB/SOFTMAT/<br>PSU support/Motion Control   |  David, Alexandru     |  04/03/2020 13:00 CR11                    |  [Link](https://github.com/ISISComputingGroup/IBEX/wiki/06-03-2020-Support-Groups-Instrument-Demo) |

## December 2018

Instrument Scientists Team | IBEX Demo Team        | Date/Time            | Feedback
-------------------------- | --------------------- | ---------------------|--------------
**Crystallography**        |                       |                      |
ENGIN-X/IMAT/HRPD          | Aaron, Dom            | 2018-12-03 11:00     | [Link](https://github.com/ISISComputingGroup/IBEX/wiki/2018-12-03:ENGIN-X-IMAT-HRPD-Demo)
GEM/POLARIS/SANDALS/INES        | John, Gareth     | 2018-11-23 14:00     | [Link](https://github.com/ISISComputingGroup/IBEX/wiki/2018-11-23:-GEM-SANDALS-POLARIS-INES-demo)
**Excitations**            |                       |                      |
MAPS/MERLIN/ALF            | Thomas, Alistair      |  2018-12-04 11:00     | [Link](https://github.com/ISISComputingGroup/IBEX/wiki/2018-12-04---ALF-MAPS-MERLIN-demo)
**Large Scale Structures** |                       |     |
LARMOR/ZOOM                | Freddie, Tom          |  2018-12-04 14:00     | [Link](https://github.com/ISISComputingGroup/IBEX/wiki/2018-12-04:-LARMOR-ZOOM-demo)
**Molecular Spectroscopy** |                       |     |
IRIS/VESUVIO/TOSCA/OSIRIS  | Rory, Chris           | 2018-11-22 14:00     | [Link](https://github.com/ISISComputingGroup/IBEX/wiki/2018-11-22:-IRIS-VESUVIO-demo)
**Other**                  |                       |     |
EMMA/MUONFE/RIKENFE        | Rory, Thomas | 2018-12-04 15:00      | [Link](https://github.com/ISISComputingGroup/IBEX/wiki/2018-12-04---RIKENFE,-MUONFE,-EMMA-demo)

### June/July 2018

Instrument Scientists Team | IBEX Demo Team        | Date/Time
-------------------------- | --------------------- | ---------------
**Crystallography**        |                       |                
ENGIN-X/IMAT/HRPD          | John, Rory, Gareth    | 28 June 2018 11:00
GEM/POLARIS/SANDALS        | Dom, Tom              | 6 July 2018 14:00
**Excitations**            |                       |
MAPS/MERLIN/ALF            | Tom, Alistair         | 2 July 2018 15:00
**Large Scale Structures** |                       |
LARMOR/ZOOM                | Freddie, Rory         | 9 July 2018 11:30
**Molecular Spectroscopy** |                       |
IRIS/VESUVIO               | David, Alistair       | 03 July 2018 @ 15:00
**Other**                  |                       |
EMMA/MUONFE/RIKENFE        | John, Kathryn         | 18 July 2018 @ 15:00

### February 2018

Instrument Scientists Team | IBEX Demo Team        | Date/Time
-------------------------- | --------------------- | ---------------
ALF                        | John, Eilidh          | 10:30, 28/2/18
EMMA                       | John, David           | 10:30, 22/3/18
ENGINX                     | Adrian, Aidan         | 15:00, 28/2/18
HRPD                       | Tom, Eilidh           | 10:30, 14/3/18
IMAT                       | Freddie, Kathryn      | 13:30, 08/3/18
IRIS                       | Tom, David            | 11:00, 29/03/18
LARMOR                     | Dom, Kathryn          | 11:00, 14/3/18
MERLIN                     | Thomas, Aidan         | 15:30, 05/3/18
MUONFE                     | Freddie, Aidan        | 
POLARIS                    | Adrian, Eilidh        | 14:00, 27/2/18
RIKENFE                    | Not needed            | Not needed
SANDALS                    | Dom, Gareth           | 15:00, 22/3/18
VESUVIO                    | Thomas, Gareth        | Scientists not available
ZOOM                       | John, Kathryn         | 14:00, 28/2/18

### October 2017

Instrument Scientists Team | IBEX Demo Team        | Date/Time
-------------------------- | --------------------- | ---------------
ALF                        | John, Adrian          | 16:00, 08/11/17
ENGINX                     | Dom, Matt, Sam        | 10:30, 08/11/17
HRPD                       | Adrian, Thomas        | 09:00, 30/10/17
IMAT                       | Matt, David, John     | 11:00, 07/11/17
IRIS                       | Dom, Tom              |
LARMOR                     | Adrian, Chris         | 
MERLIN                     | Freddie, Tom          | 15:00, 31/10/17
MUONFE                     | Adrian, Tom           | 14:00, 30/10/17
POLARIS                    | Thomas, Freddie       | 14:00, 08/11/17
RIKENFE                    | /                     | Not needed
VESUVIO                    | Tom, Gareth           | 
ZOOM                       | Kathryn               | Done

### May 2017

Instrument Scientists Team | IBEX Demo Team        | Date/Time
-------------------------- | --------------------- | ---------------
ALF                        |                       |
IMAT                       | Adrian, Freddie       | 15/6/17 15:00-15:30
HRPD                       | Adrian, Matt          | 12/6/17 14:00-14:30
IRIS                       | Chris, John           | 8/6/17 13:00-13:30 
LARMOR                     | John, David           | 26/6/17 11:00-11:30 
MUONFE                     | Kathryn, (Tom?)       | 19/6/17 15:00
POLARIS                    | Tom, Matt             | 19/6/17 11:00-11:30
VESUVIO                    | Tom, Matt             | 21/6/17 13:30-14:00
ZOOM                       | Kathryn, Tom          | 9/6/17 14:00
