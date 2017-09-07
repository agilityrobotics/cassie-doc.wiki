ESI files have ".bin" extensions and are uploaded to the Medulla using the [ET9000 EtherCAT Configurator](https://www.beckhoff.com/english.asp?ethercat/et9000.htm) software.

* Unplug the Pelvis Medulla from the Jetway Target PC (indicated below by the red arrow).

[[Images/Pelvis Medulla.jpg]]

* Connect the now available RJ45 port on the Pelvis Medulla to your computer.
* Turn robot logic power on.
* Open the EtherCAT Configurator.
  * Right click on **I/O Devices** and select **Scan Devices...**.
  * The Ethernet device on your computer connected to the robot should be checked.
  * Click **OK** to add the device and hit **OK** to scan boxes.
  * If no device is checked, verify your connection to the robot.
* All 13 slave devices should appear as shown below after scanning. If slaves are missing or out of order, check power and ethernet connections in the robot. Your device number may vary.

[[Images/Slave Devices.jpg]]

* Select your loaded EtherCAT Device
  * Navigate to the **Online** window
  * Change the master state to **INIT** and then back to **OP**.

[[Images/Online Window.jpg]]

* Select the slave you would like to reprogram
  * Navigate to the **EtherCAT** window, and open the **Advanced Settings...**.
  * Expand the **ESC Access** list.
  * Expand the **E2PROM** list and select **Hex Editor**.

[[Images/Hex Editor.jpg]]

* Click **Read from File...** and navigate to the ESI file you would like to write to the slave.
* After confirming the EEPROM has been written, the changes will take effect after resetting the robot logic power.
