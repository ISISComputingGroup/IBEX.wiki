Tasks to perform on the next cycle shutdown day:

## All instruments
1. Run the script in `C:\Instrument\Apps\EPICS\misc\upgrade\master\install_scripts\instrument_upgrade.bat`. Follow any prompts which are given.

## Merlin

1. Remove the logging on the ORC_position block and add in two blocks for measured frequency and amplitude. (From Helen to help us get rid of questions about nexus files)

## Polaris

1. In the component keithley_voltage, set the IEOS and OEOS macros to be `\\r` (note the double backslash). This change can only be done if https://github.com/ISISComputingGroup/IBEX/issues/2695 has been deployed to the instrument.
