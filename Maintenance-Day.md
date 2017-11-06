Tasks to perform on the next cycle shutdown day:

## All instruments
1. Increase the memory for the instrument.
    1. Shutdown the ndx
    1. Log into the ndh as admin (`mstsc /v<machine> /admin`
    1. Log on as administrator
    1. In the hyper v increase the memory to 8192; if already bigger than this leave it
1. Run the script in `C:\Instrument\Apps\EPICS\misc\upgrade\master\install_scripts\instrument_upgrade.bat`. Follow any prompts which are given.

## Merlin

1. Remove the logging on the ORC_position block and add in two blocks for measured frequency and amplitude. (From Helen to help us get rid of questions about nexus files)
