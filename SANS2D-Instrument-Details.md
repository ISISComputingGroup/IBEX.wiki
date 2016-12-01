This page contains information pertinent to the IBEX sections of SANS2D.

SANS2D is a SECI instrument, but uses the IBEX interactions for dealing with the CAEN HV.

As such, it has some setup which is not automated, but is needed to function correctly.

If NDXSANS2D is restarted, then, you will need to run start_inst (the version of IBEX is still currently that old, as the CAEN hasn't changed in that time). This should run the reduced version of the start_inst code, but it does kill SECI as well as everything else. After this SECI can be restarted.

If the HVCAEN_01 IOC doesn't automatically start, then either use the console to connect and start the IOC, or use the reset comms button on the CAEN VI which will start the IOC via the console in the background.