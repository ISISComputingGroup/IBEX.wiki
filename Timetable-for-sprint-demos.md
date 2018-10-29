# Demos for current sprint (ending February 2018)

## Enhancements since last release

Items to discuss at a sprint review meeting

### Features

- Tasks needed for shared python areas.

### Devices

- Oxford instruments 7.5T Magnet [ZOOM]
- Gamry [IMAT]
- Keithley 2700 [HIFI]
- Couette cell [LARMOR]
- Julabo improvements, setting sensor control on setpoint (external/internal)
- Improve Motion Set Points (raise error on invalid setpoints, in position only when within tolerance of set point)
- Ability to stop Beckhoff motor, parameters archived and autosaved, non-integer steps allowed [IMAT]
- New homing modes for the McLennan, constant velocity move and zero
- Add PID table to triton
- Galil homing routines now use the same acceleration as normal moves
- MK3Chopper communication reconnect (without memory leak)

### UI

- PyDev Console keeps history across sessions
- Allow option to either add to existing plot or create a new plot when right clicking a block
- E4 updates
- Fix synoptic greyed out on startup bug
- NICOS improvements, output in UI, start/stop/resume script, view queue
- Added column sorting on most tables in the GUI.
- TPG300 and JulaboFP50 OPI graphs update on heartbeat, updated TPG300 layout
- Eurotherm OPI: Prevent autofocus on toggle ramp button
- Display units in log plotter perspective.
- Fix disconnected monitor blocks

### Server

- Improve spectra freeze, fixed the underlying ioc but still needs fixing in the GUI
- Reduced logging for repeated messages on stream devices
- Jaws reflect setting low level motor values in higher level

### Genie Python 

- Inform the user that load() may not be the function they were expecting


## Timetable

Instrument Scientists Team | IBEX Demo Team        | Date/Time
-------------------------- | --------------------- | ---------------
**Crystallography**        |                       |                
ENGIN-X/IMAT/HRPD          |                       | 
GEM/POLARIS/SANDALS        |                       | 
**Excitations**            |                       |
MAPS/MERLIN/ALF            |                       | 
**Large Scale Structures** |                       |
LARMOR/ZOOM                |                       | 
**Molecular Spectroscopy** |                       |
IRIS/VESUVIO               |                       | 
**Other**                  |                       |
EMMA/MUONFE/RIKENFE        |                       | 


Rather than inviting all scientists to the end of sprint demo, a couple of developers will now be demonstrating IBEX to each instrument group separately at a time convenient to them. Such demos will occur in the weeks following an end of sprint and can be tailored for particular instrument interests.
  
Sprint demos will:

- Illustrate the changes made to IBEX during a sprint to instrument scientists
- Get feedback on these changes 
- Encourage instrument scientists to share experiences with IBEX, positive and negative, with the IBEX team

There should be two people on each team, if possible we should try and have this as one Tessella and one ISIS person. Everybody who is part of the IBEX project should always be involved in at least one demo. (See [Dev Wiki](https://github.com/ISISComputingGroup/ibex_developers_manual/wiki/Regular-Demos-of-IBEX-to-Scientists) for more details)

## Previous sprints/releases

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
