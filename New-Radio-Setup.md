This document covers the procedure for updating the firmware on the [FrSky Taranis X9D-Plus](https://www.amazon.com/FrSky-Taranis-16-channel-2-4ghz-Transmitter/dp/B00MYORSW8) radio, and setting it up to work with the receiver in Cassie.

# Setting up Radio
* Put the radio in firmware update mode (hold the two horizontal trim buttons toward center and turn on the power switch) before attaching to a computer with a USB cable
* Start the [OpenTX Companion Software](http://www.open-tx.org/2017/12/16/opentx-2.2.1) and open the [_CassieModel.eepe_](../raw/master/Radio-Setup/CassieModel.eepe) file _(If this is your first time opening the OpenTX Companion Software, simply click "OK" when prompted to edit settings)_
* On the left hand side of the Companion, there are three download icons (denoted by red downward arrows) for downloading model and settings, radio backup, and firmware. Select each in turn, and specify either [_TaranisFirmware.bin_](../raw/master/Radio-Setup/TaranisFirmware.bin) or [_RadioBackup.bin_](../raw/master/Radio-Setup/RadioBackup.bin) as appropriate from the Companion Files folder. (The model and settings will be downloaded from the open _CassieModel.eepe_ file)
* When updating the firmware, the opening splash screen can be changed by selecting the "Use another start screen" radio button, and selecting the [_FrskyAgilityLogo.bmp_](../raw/master/Radio-Setup/FrskyAgilityLogo.bmp) file
* Next, press the "SD Card Synchronization" button in the top menu and select the unzipped [SD Card Image](../raw/master/Radio-Setup/SD_Card_Image.zip) for the "Local Folder". The SD Card packaged with the Taranis is prone to failure and we would recommend replacing it with a higher quality card. The SD Card can be found in the battery compartment on the back of the radio
* Finally (Do this step last), calibrate the analog inputs on the radio by following the instructions [here](https://github.com/agilityrobotics/agility-cassie-doc/wiki/Radio#user-content-how-to-calibrate)

# Pairing the Radio with the Receiver
* Disconnect all wires from the receiver (Remember where they went!)
* Use 100mil jumpers to connect channels 1 to 2 and 3 to 4 along the top row, and reattach the fully populated connector (Red, Black, Orange) into one of the bottom sockets, as shown in the pictures below
<img src="../wiki/Images/Radio Setup Jumpers.png" width="584" height="264" />

* Press and hold down the F/S button on the receiver while turning on Cassie's logic power. The "LED" indicator should have both green and red LEDs illuminated
* Press the menu button on the radio, followed by the page button. You should see the "MODEL SETUP" page on the radio screen
* Scroll down using the "+" and "-" buttons until the "[Bind]" option is highlighted
* Press the "ENT" button on the radio. Wait for the radio to beep and for the receiver's red LED to begin blinking. This will happen quickly, and the radio will not stop periodically beeping
* Power off the receiver
* Reconnect the wires in the standard configuration and remove the jumpers from the receiver
* Your Taranis X9D-Plus is now paired with your Cassie machine and ready for operation