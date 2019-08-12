The nGEM detector is a portable detector with its own laptop, it is installed by detector group.

The nGEM IOC is usually installed and run on the laptop, it should already be present unless the laptop has changed. It basically runs like a mini-inst. You need the nGEM IOC and the gateways, there should be two shortcuts on the desktop to start these. If it has moved instrument you will need to edit config_env_base to change the PV prefix. The IOC is an areaDetector based IOC and talks via a TCPIP link to the detector, which is on a private IP address. The IOC does not need to know the detector IP address - it talks to the detector program which is on localhost, detector group will start this program (called ngem_server I think)

After a run is ended data is copied to `C:\Users\det_mgr\nGEM_data` on the laptop into a directory with the instrument run number added. 

You may need to change the port on the NGEMIP ioc macro, but probably not - detector group will tell you if you do