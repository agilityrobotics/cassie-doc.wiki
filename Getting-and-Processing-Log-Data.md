Every time the Cassie Real-Time Subsystem is run, log data is saved to the local hard drive of the target machine. This log data is overwritten after every run, so in order to get data off of the robot follow the steps on this page before running the Cassie Real-Time Subsystem again. 

# Creating a Blank SLRT USB
A blank SLRT USB has the Simulink Real-Time kernel, but no application. When boot from the target PC, the kernel will enable the development computer to connect through the Simulink Real-Time Explorer interface.

# Copying Files from Target Computer
* Follow the procedure in [[Setting Up Development PC]]. 
* Boot the target computer from the blank SLRT USB drive
* Start the Simulink Real-Time Explorer by typing ```slrtexplr``` in the Matlab command window on the development computer
* Make sure all of the host/target settings