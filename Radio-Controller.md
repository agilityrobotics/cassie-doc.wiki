The radio included with Cassie is the Taranis x9d plus. Information and user’s manual can be found on the [FrSKY](https://www.frsky-rc.com/taranis-x9d-plus-2/) website.

⚠ **WARNING**: The radio is shipped with all the correct firmware and settings to work with Cassie, so manually upgrading the firmware or changing the settings without instructions from an Agility Robotics Engineer could result in loss of functionality.

# USAGE

When the radio is powered on, you should see the screen below appear after the Agility Robotics splash screen.

From here, holding the **PAGE** button for ~1 second will take you to the Cassie Telemetry interface. Depending on the state Cassie is in, you will see different telemetry screens, as summarized below.

| Screen | Meaning |
| ----- | ------------------------ |
| Image | Cassie is not powered on |
| Image | Cassie is powered on, but the control computer has not loaded |
| Image | Cassie is powered on and is receiving telemetry from the control computer |

The baseline telemetry screen (as shown in the third row above) gives basic information about the robot’s status. The bar at the top of the screen shows remaining battery life, and the MESSAGE table displays the 4 highest priority messages from the core Cassie software. These messages can be either information ( → ), warnings ( ! ), or errors (X). 
* Information messages give updates about the status of the robot, or about its level of calibration, and are low priority.
* Warnings are messages that require attention, but will not cause the robot to stop functioning. Examples include low battery or high motor amplifier temperatures. 
* Errors are events that will make the robot stop functioning, and are generally unrecoverable events. Examples include critical battery level, ethercat errors, and critical temperatures. 
Any time a warning is received by the radio, a chime will sound to draw attention to it, and will continue to sound every minute until there are no errors or warnings active.

If the **PAGE** button is pressed (not held) while on the basic Cassie status page, the radio will display a set of 9 feedback signals that are set by the customer’s control code. In the control code, a 9 element array can be written to the CassieInputs object via *inputs.setRadioChannels(value)*, and will be displayed on this screen. This values are displayed as integers so you will have to scale your values accordingly.

# INPUT CONFIGURATION

# CALIBRATION