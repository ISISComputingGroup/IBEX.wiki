Tasks to perform on the next maintenance day Oct 2017:

## MuonFE

- Check the connection of power supplies. They should all be on an connected. Sort them out if they are not.

## All Instruments

- MySql Logging
    1. Replace my.ini with current one in epics\SystemSetup
    2. Restart mysql service
    3. Delete any general.log and binary logs (Log-bin.*) in `Instrument\Var\MySQL\data`
    4. Ensure they do not reappear (within 30s)