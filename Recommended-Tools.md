Below is a list of all recommended tools for maintaining and repairing a Cassie robot.

# Mechanical
* Metric and standard hex key sets.
  * We recommend a set of T-Handles for better torque feedback to reduce the chance of stripping any screws and a set of L-Handles for hard to reach spots.
* Screwdriver set with a good range of sizes.
## Spare parts
Vibrations caused by walking with Cassie can cause many of the exterior screws to work loose over time. You should periodically check all visible screws and tighten them if they are loose. If you lose any of these screws, consult the list below to order spares. 
* Toe actuator cover screws, Mcmaster 91294A012, QTY 16/robot
* Toe output crank screws, Mcmaster 90128A183, QTY 24/robot
* Thigh cover screws, small, Mcmaster 90128A184, QTY 32/robot
* Thigh cover screws, large, Mcmaster 95263A134, QTY 8/robot
* Connecting rod shoulder screw, Mcmaster 90337A197, QTY 6/robot
* Gimbal cover screws, Mcmaster 95263A146, QTY 12/robot
* Pelvis rear cover screws, Mcmaster 91306A661, QTY 4/robot
* Shoulder shell screws, Mcmaster 91294A239, QTY 8/robot
* Top interface panel screws, Mcmaster 91263A821, QTY 8/robot
* Handle screws, Mcmaster 92290A320, QTY 4/robot
* Pelvis mounting screws, Mcmaster 91294A239, QTY 4/robot
* Knee calibration screws, Mcmaster 91294A288, QTY 4/robot
* Drive connecting screws, Mcmaster 90128A264, QTY 24/robot
* Drive connecting lock washers, Mcmaster 91111A129, QTY 24/robot


# Electrical
* A digital multi-meter and oscilloscope/logic analyzer can be useful for troubleshooting.
  * Fast continuity mode response will prevent false negatives
  * An oscilloscope/logic analyzer with bandwidth >=100MHz is sufficient

# Wiring
There are four main types of electrical connections made in Cassie, each with their own crimping solution.
* Signal/Low Current (**< 1A**) Power Connections: ***Molex Picoblade*** *(See table below for use quantities)*
  * [Crimps](https://www.digikey.com/product-detail/en/molex-llc/0500798000/WM1142CT-ND/467835)
  * [Housings](https://www.digikey.com/products/en/connectors-interconnects/rectangular-connectors-housings/319?k=&pkeyword=&pv28=74&FV=fffc0017%2Cfffc0384%2C1f140000%2Cffe0013f%2Cffec1468%2Cffec146a&mnonly=0&ColumnSort=0&page=1&stock=1&quantity=0&ptm=0&fid=0&pageSize=500)
  * [Crimper](https://www.digikey.com/product-detail/en/molex-llc/0638190300/WM9984-ND/2193029)
  * [Pre-Crimped Wires](https://www.digikey.com/products/en/cable-assemblies/jumper-wires-pre-crimped-leads/453?k=picoblade&k=&pkeyword=picoblade&pv317=7&FV=ffe001c5&mnonly=0&ColumnSort=0&page=1&stock=1&quantity=0&ptm=0&fid=0&pageSize=500)

| # of contacts | # of housings used in Cassie |
| --- | --- |
| 2 | 31 |
| 3 | 4 |
| 4 | 20 |
| 5 | 1 |
| 6 | 28 |
| 8 | 1 |
* Medium Current (**< 8.5A**) Power Connections: ***Molex Micro-Fit Jr.*** *(4 housings per robot)*
  * [Crimps](https://www.digikey.com/product-detail/en/molex-llc/0430300038/WM13070CT-ND/6098602)
  * [Housings](https://www.digikey.com/product-detail/en/molex-llc/43645-0200/WM1845-ND/268974)
  * [Crimper](https://www.digikey.com/products/en?mpart=0638111000&v=900)
  * [Pre-Crimped Wires](https://www.digikey.com/products/en/cable-assemblies/jumper-wires-pre-crimped-leads/453?k=micro-fit)
* High Current (**< 45A**) Power Connections: ***Anderson Power Pole PP45*** *(58 housings per robot)*
  * [Crimps](https://powerwerx.com/anderson-261g2-powerpole-contact-pp45)
  * [Housings](https://powerwerx.com/anderson-powerpole-colored-housings)
  * [Crimper](https://powerwerx.com/tricrimp-powerpole-connector-crimping-tool)
* Ethernet: ***RJ45*** *(25 housings per robot)*
  * [Crimps](https://www.digikey.com/product-detail/en/cinch-connectivity-solutions-aim-cambridge/32-5998UL/J10089-ND/2096751)
  * [Crimper](https://www.digikey.com/product-detail/en/jonard-tools/UC-864/K582-ND/3880239)

A few Cassie components require other crimping solutions for a single connection.
* VectorNav VN-100: ***Harwin Datamate*** *(1 housing per robot)*
  * [Housing/Crimps](https://www.digikey.com/product-detail/en/harwin-inc/M80-4801005/952-2056-ND/3728020)
  * [Pre-Crimped Wires](https://www.digikey.com/product-detail/en/harwin-inc/M80-9110099/952-2981-ND/4953226)
  * Loose crimps and a crimper are also available on Digikey but are not recommended due to the price and infrequency of use
* X8R Radio Receiver: ***Futaba J*** *(2 housings per robot)*
  * [Crimps/Housings](https://www.pololu.com/product/1926)
  * [Crimper](https://www.pololu.com/product/1928)
* Battery Data Connection: ***Molex SL Series*** *(1 male and 1 female housing per robot)*
  * Crimps
    * [Male](https://www.digikey.com/product-detail/en/molex-llc/0016020077/WM2563CT-ND/1656205)
    * [Female](https://www.digikey.com/product-detail/en/molex-llc/16-02-0069/WM2562CT-ND/1656204)
  * Housings
    * [Male](https://www.digikey.com/product-detail/en/molex-llc/0701070005/WM2537-ND/208911)
    * [Female](https://www.digikey.com/product-detail/en/molex-llc/50-57-9406/WM2904-ND/115038)
  * [Crimper](https://www.digikey.com/products/en?mpart=0638111000&v=900)