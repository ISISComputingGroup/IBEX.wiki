caSnooper is a tool to analyse EPICS name broadcasts, it is good for spotting misnamed PVs as
you will see continued broadcasts for the name with no reply. It is built as part of our EPICS
build so one you type config_env you will have access.

The following typed at a command line will run caSnooper for 30 seconds and print a report
containing the top 10 names being looked for

    caSnooper -t30 -p10

It prints the lookup frequency in Hz. Initially names are looked for rapidly, but this
backs off over time and 0.7 is a typical long term frequency. You can also type e.g.

    caSnooper -t10 -l1

which will print all lookups occurring more frequently than 1Hz

Another useful option is  -c  it is like -p above, but will also check for existence of the
PV. In the resulting listing a   NC   means "not connected" i.e. PV does not exist. -c0 or
-p0 means check/print all PVs found.

## Checking IOCs

* start caSnooper on one window as e.g.      _caSnooper -t30 -c0 > snoop.log_
* restart the IOC under test
* look at the generated report
 