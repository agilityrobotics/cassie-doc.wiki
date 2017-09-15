Medulla firmware files have ".elf" extensions and are flashed onto the microcontroller using [Atmel Studio](http://www.atmel.com/microsite/atmel-studio/) and the [Atmel-ICE programmer](https://www.digikey.com/product-detail/en/microchip-technology/ATATMEL-ICE/ATATMEL-ICE-ND/4753379). The 50-mil 10-pin mini squid cable will need to have a Molex Picoblade 8-pin connector crimped onto it in order to connect to a Medulla.

[[Images/Medulla JTAG Pinout.png]]

Once the programming cable is made you can begin the following procedure:
* Plug the Picoblade cable into the AVR port on the Atmel-ICE and the target Medulla's JTAG port located near the RJ45 connector.

[[Images/Medulla JTAG.jpg]]

* Connect the Atmel-ICE to your computer via USB and apply power to the Medulla.
* Open Atmel Studio and navigate to **Tools -> Device Programming**.
  * Choose the Atmel-ICE programmer from the drop-down **Tool** menu. 
  * Choose **AT32UC3C1512C** from the drop-down **Device** menu.
  * Choose **JTAG** from the drop-down **Interface** menu.
  * Click **Apply** then **Read**.
* Navigate to the **Memories** page and browse for the **.elf** file under **Flash (512 KB)**.
  * Hit **Program** and check that the flash is successfully programmed and verified.