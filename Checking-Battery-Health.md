# Installation
The scripts are stored as .zip files containing the .exe and all other required files for the script to run. Extract all of the files and run the .exe file in place to execute the script. You may get a notification stating that Windows is protecting your PC by not allowing the script to run, but clicking *"more info"* presents the option to *"Run anyway"*.

> **Download Link**: [BMSStatusChecker.zip](../raw/master/Scripts/BMSStatusChecker.zip)

# How to Check Battery Health
The BMSStatusChecker script presents information about the current battery state. Plug the BMS into your computer using the provided USB->Serial cable and run the script. After you select the appropriate COM port, the script will measure the voltage of each series cell group in the battery and report minimum, maximum, average and standard deviation of the cell voltages. It will also report the state of charge estimation, pack voltage, percent imbalance of the pack, battery temperature, and current measurement.  

**Nominal Voltage:** Cell voltage should always be between ~2.8 V and 4.2 V, for a pack voltage range of 33.6 V to 50.4 V.

> ⚠ **CAUTION**: Absolute minimum cell voltage is 2.5 V. Discharging below this value will damage the cells.  

**Imbalance:** Some level of imbalance will occur during discharge of the pack, but a fully charged pack should have less than 0.25% imbalance.

**State of Charge:** The state of charge estimator is conservative, so at 0% the battery should be charged immediately, but there is no danger of damaging the pack.