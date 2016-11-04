## Mclennan motors
This page is intended to contain any useful notes specific to McLennan motors. For more general notes about motors, look at the [motion control](motion-control) pages.

### Velocity
The McLennan motor velocity is set with the *VELO***n** IOC macros. The value set is in `mm/second`. The motor resolution is set with the *MRES***n** IOC macros and as in units of `mm/step`. The velocity value set on the device will be the velocity divided by the motor resolution, and will be in units of `step/second`.

### Acceleration
Acceleration is far less intuitive than velocity. The acceleration value on the device is the acceleration in units of `step/s^2`. It is calculated as the IOC macro values of velocity divided by the product of the motor resolution and acceleration. The IOC macro acceleration is therefore the number of seconds under linear acceleration to reach maximum speed.

### Setting the motor offset
*Note that this applies equally to other motor types.*

Sometimes it is desirable to change the reported position of the motor without it physically moving, effectively changing the origin of the axis. This can be achieved through EPICS by applying an offset to the reported motor position. In order to apply a fixed offset:

1. Start the motor IOC
1. Go into the `Motors` perspective in the client
1. Bring up the OPI for the desired motor by double clicking the relevant square in the table
1. Click on `More details...`
1. In the `Calibration` section, switch `Cal` from `use` to `set`
1. Either
    1. Change the `Off` field to apply an offset to the current position
    1. Change the current position directly by changing the `MoveAbs` `User` field in the `Drive` section
1. **Don't forget** to switch the `Cal` field back to `Use` once you're done or the motor won't move.

### Homing
The McLennan driver is currently set so that it will execute a constant velocity (`CV`) move to the next limit switch at a velocity equal to the base velocity. The base velocity is set to match the main velocity set via the IOC macros at startup. This can be edited in the motor details panel.