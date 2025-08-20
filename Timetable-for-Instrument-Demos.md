> [Wiki](Home) > [Timetable for Instrument Demos](Timetable-for-Instrument-Demos)

## Group A Timetable - January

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


Rather than inviting all scientists to the end of sprint demo, a couple of developers will now be demonstrating IBEX to each instrument group separately at a time convenient to them. Such demos will occur in the weeks following an end of sprint and can be tailored for particular instrument interests.

Instrument scientist details for the various groups can be found [here](https://www.facilities.rl.ac.uk/isis/computing/instruments/Instrument%20Documents/Instrument%20Demo%20Contacts.xlsx) if they are not listed then look them up [here](https://www.isis.stfc.ac.uk/Pages/Instrument-Scientists.aspx) and support groups [here](https://stfc365.sharepoint.com/:w:/r/sites/IBEX/_layouts/15/Doc.aspx?sourcedoc=%7B1EC5059B-C1CB-46E2-A420-C96707E4C2B4%7D&file=Support%20Contacts.docx&action=default&mobileredirect=true).
  
Sprint demos will:

- Illustrate the changes made to IBEX during a sprint to instrument scientists
- Get feedback on these changes 
- Encourage instrument scientists to share experiences with IBEX, positive and negative, with the IBEX team

There should be two people on each team. Everybody who is part of the IBEX project should always be involved in at least one demo. (See [Dev Wiki](https://isiscomputinggroup.github.io/ibex_developers_manual/processes/meetings_with_scientists/Regular-Demos-of-IBEX-to-Scientists) for more details)

### Draft email/meeting invitation
> 
Dear all,

We would like to schedule a quick meeting to demonstrate the new features of IBEX to you and to gather some feedback. These features are outlined in the release notes as specified here. **ADD LINK**

In particular, this is an opportunity:
-    For us to demonstrate the latest changes in IBEX
-    For you to give us any feedback, good or bad, about IBEX
-    For you to tell us about any new kit or changes to existing kit which may affect the control system
-    For you to ask any questions you might have about IBEX
-    For you to request any new features

It would be useful for at least one representative from each instrument to come to this meeting if possible.  Please forward this invitation to anyone who we’ve inadvertently missed or you think should be there.

Thanks in advance,

**_Insert Hostname(s) here_**

## [Previous sprints/releases](Previous-sprints-releases)
After demos are complete update the [the previous releases page](Previous-sprints-releases) to reference this as the most recent release and add the demo timetable to it.