Tasks to perform on the next maintenance day Oct 2017:

## MuonFE

- Check the connection of power supplies. They should all be on an connected. Sort them out if they are not. (required hotfix https://github.com/ISISComputingGroup/EPICS-ioc/commit/4454ecf8f3f1d0bc324af6cf134c45ef5ef39ad0)

## Merlin

- Move Database to var/mysql
    - Open services.msc
    - Ensure that the process is running under NETWORK SERVICE and copy the command line (screen shot)
    - Open command line in admin mode
    - Remove the old service: "C:\Program Files\MySQL\MySQL Server 5.7\bin\mysqld" --remove MySQL57
    - Backup the data
    - Move the data file from `C:\ProgramData\MySQL\data` to `C:\Instrument\Var\mysql\data`
    - Create a new service: `"C:\Program Files\MySQL\MySQL Server 5.7\bin\mysqld" --install MySQL57 --defaults-file="C:\Instrument\Var\mysql\my.ini"
    - Set the user running the service: LogOn tab -> This account to NETWORK SERVICE no password (this removes the notes and when you click start adds them back in)
    - Start the service
- Update to IBEX 4.1.0
- Setup Collimator
    - C:\Instrument\Settings\config\NDXMERLIN\configurations\galil\galilX.cmd beeds to be renamed to correct galil
    - C:\Instrument\Settings\config\NDXMERLIN\configurations\galil\oscillatingCollimator.cmd update to be correct numbers:
        - epicsEnvSet "CONTROLLER_NUMBER" "1"
        - epicsEnvSet "MOTOR_NUMBER" "3"

## All Instruments
- Stop the instrument
- MySql Logging
    1. Replace my.ini with current one in epics\SystemSetup (ENGIN-X only)
    1. Delete any existing xmy.ini files
    2. Restart mysql service
    3. Delete any general.log and binary logs (Log-bin.*) in `Instrument\Var\MySQL\data`
    4. Ensure they do not reappear (within 30s)
    5. Restart the instrument (don't do this if you are applying the next change too)
- Apply change #2672:
    1. EPICS/ISIS/inst_server/master/ArchiverAccess/archiver_access.py change line 83 to sleep(60)
        1. Change already made on (not restarted):
        - [X] ALF
        - [X] HRPD
        - [X] IMAT
        - [X] IRIS
        - [X] LARMOR
        - [X] MERLIN
        - [X] MUONFE
        - [X] POLARIS
        - [X] VESUVIO
        - [X] ZOOM
        - [ ] ENGINX (they use this)
    1. Restart the instrument



## Prep

 Email all instrument scientists and check is ok to restart ibex and mysql. - Done