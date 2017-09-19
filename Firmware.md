# Updating Battery Firmware  
Battery firmware files have ".elf" extensions and are flashed onto the microcontroller using [Atmel Studio](http://www.atmel.com/microsite/atmel-studio/) and the [Atmel-ICE programmer](https://www.digikey.com/product-detail/en/microchip-technology/ATATMEL-ICE/ATATMEL-ICE-ND/4753379). The IDC flat cable with 10-pin 50-mil connector and 6-pin 100-mil connector will be used to connect to the battery.

[[Images/Battery Cable.jpg]]

> ⚠ **WARNING**: Shock Hazard: This process requires the battery's electronics cover to be removed. With the battery electronics exposed, ***EXTREME CAUTION*** should be exercised to prevent foreign objects from entering the pack.

* Remove the battery's electronics cover with a screwdriver.
  * **Be careful** to not strip the screws.
  * **Be careful** to prevent any objects from entering the pack.
* "Wake up" the microcontroller by plugging in the charger’s data cable. **DO NOT** connect the battery's power terminals.
* Plug the IDC flat cable into the AVR port on the Atmel-ICE using the 10-pin connector at the end of the cable and plug the 6-pin connector into target battery's ISP header with the nub facing away from the battery terminals.

[[Images/Battery ISP.jpg]]

* Connect the Atmel-ICE to your computer via USB.
* Open Atmel Studio and navigate to **Tools -> Device Programming**.
  * Choose the **Atmel-ICE** programmer from the drop-down **Tool** menu.
  * Choose **ATtiny167** from the drop-down **Device** menu.
  * Choose **ISP** from the drop-down **Interface** menu.
  * Click **Apply** then **Read**.
* Navigate to the **Memories** page and browse for the **.elf** file under **Flash (16 KB)**.
  * Click **Program** and check that the flash is successfully programmed and verified.  

# Updating Medulla Firmware  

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