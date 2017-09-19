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