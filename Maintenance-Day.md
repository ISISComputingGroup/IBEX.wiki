Tasks to perform on the next maintenance day Oct 2017:

## MuonFE

- Check the connection of power supplies. They should all be on an connected. Sort them out if they are not.

## LET

- Update to IBEX 4.1.0

## All Instruments

- MySql Logging
    1. Replace my.ini with current one in epics\SystemSetup
    1. Delete any existing xmy.ini files
    2. Restart mysql service
    3. Delete any general.log and binary logs (Log-bin.*) in `Instrument\Var\MySQL\data`
    4. Ensure they do not reappear (within 30s)
    5. Restart the instrument
- Apply change #2672:
    1. EPICS/ISIS/inst_server/master/ArchiverAccess/archiver_access.py change line 83 to sleep(60)
        1. Change already made on (not restarted):
        - [ ] ALF
        - [ ] HRPD
        - [ ] IMAT
        - [ ] IRIS
        - [ ] LARMOR
        - [ ] MERLIN
        - [ ] MUONFE
        - [ ] POLARIS
        - [ ] VESUVIO
        - [ ] ZOOM
    1. Restart the inst.
