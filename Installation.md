### Motherboard Revision Differences
Most differences which matter to the UltraPIF are concerning the PLL chips. Newer revisions use a combined PLL with two crystals where older ones use two PLL chips.

### Removing the PIF
Remove the original PIF-NUS chip (U6) using hot air. It's best to keep the chip in a safe place just in case you need it someday.

### Adapter Board
Solder the Adapter board to where the original PIF was placed. Pay attention that the R, G and G pads are at the bottom.

![Adapter installed](./images/adapter_installed.jpg) 
![Adapter installed](./images/adapter_installed2.jpg)

### LED Board
First remove the original power LED of the N64.

Mount the LED board to where the original LED was.

*Pay attention to the GND and +3V3 markings.*

GND is directly connected on the pad. For +3.3V you have to short-circuit the current limiting resistor of the original N64. If your N64 has a 0603 sized resistor (R31), you can simply use a 0603 jumper and solder it over the resistor. Other revisions use a resistor array (RA1). You can solder a wire over the two array pads (don't short the other resistors in the array) or drag +3.3V from another point directly to the LED.

![LED installed](./images/led_installed.jpg)

### Replacing the Crystal
First remove the video crystal **and** the two load capacitors.

*It seems that the crystal for the video clock is always labelled X1 over the different revisions.
If your console has two MX8330 PLLs, the PLL (U7) for the video clock sits more near the RCP.
If you have a newer version with the combined PLL MX8350 the video crystal is below the PLL (U17).*

Lift frequency selection pin of the PLL chip, so that it is not connected to the board any more. Don't break the pin, you'll need it later.

*This is pin 7 for both chips.*

Connect the FSEL pad of the UltraPIF Adapter board to the frequency selection pin.

Connect the XTAL pad of the UltraPIF Adapter board to pin 6 of the MX8330 or pin 13 of the MX8350.

*You may use the pad of the removed crystal which is connected to the respective pin.*

![MX8330 connections](./images/MX8330_connections.jpg)

![MX8350 connections](./images/MX8350_connections.jpg)
Original photo: https://nintendo64.fandom.com/wiki/NUS-CPU(P)-02

*You may use the pad of the removed crystal which is connected to the respective pin.*

### Plugging in the Interface Board
Finally the moment to connect the Interface board has come. But **be patient and careful**! The connector is very sensitive to improper plugging. You may destroy the connector(s) in this final step of the installation.

![Interface installed](./images/interface_installed.jpg)