Present: JK, DK (ExptCtrls) ; RH (Electrical Support) ; AC (Soft Matter Support) ; Cl (Cryogenics) ; NW (Motion Control) ; JN (Sample Environment Electronics)

### Introduction
* JK talked through Release Notes for versions 7.0 and 7.1 and relevant tickets highlighted.
* Stressed importance of checking scripts for Python3 compatibility, although most present do not use scripting.
* Demonstrated new Mercury iTC EPICS driver and OPI.  Showed where to read card IDs from and where to insert them as IOC macros.

### Discussion
* JN concerned about removal of support for Attocube device as may be used in future -> reassured that only removed from current release, not code base.
* JN requested update of webdashboard availability for mobile devices -> added `+1` to ticket #5366
* CL requested updates of testing on EMU, specifically Mercury iTC, and Cryomagnet SMS -> duly provided.
* CL requested demonstration of Lakeshore 372 -> noted only single channel supported currently, but satisfied that further functionality could be provided as and when required.
* CL mentioned previous request of overall view of cryogenic equipment in use -> satisfied that once current IBEX migrations and reflectometry server complete, more time for other longstanding tasks.
* NW requested update to ZOOM motion tablet project.  Pointed out would be safer as user would be physically present and could see which devices were in motion.  Offered a spare development tablet for testing by group if required -> added `+1` to ticket #4238
* NW concerned about personnel safety during IBEX testing on POLREF -> assured that person requesting moves would be present in blockhouse, and if move requested remotely, blockhouse would be searched and locked.
* AC 